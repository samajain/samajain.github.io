---
title: "Idempotency Keys: Making Retries Safe"
date: 2025-01-24T21:35:00-05:00
slug: idempotency-keys-making-retries-safe
excerpt: "Designing an idempotency layer for a payments API from scratch: key scope and storage, request fingerprints, concurrent duplicates, requests that crash halfway through an external call, recovery points, which results to store, and how long to keep keys."
categories:
  - backend
tags:
  - api-design
  - idempotency
  - payments
  - postgres
  - go
series: backend-engineering-essentials
series_part: 2
---

{% include series.html %}

A merchant's server sends `POST /v1/charges` for $125. The request reaches your API, you charge the card, and then the merchant's connection drops before the response arrives.

From the merchant's side, the request failed. Their HTTP client, quite reasonably, retries.

What happens next decides whether your API is safe to use. Without protection, you charge the card again. The customer pays $250 for a $125 order, the merchant gets an angry support ticket, and both of them trust you a little less.

**Idempotency keys** are the standard solution. The client generates a unique key for each logical operation and sends it with every attempt. The server guarantees that, for a given key, the operation happens at most once, and every attempt gets the same result.

The idea is simple. Implementing it correctly has more edge cases than almost anything else in a payments API. In this post we'll build an idempotency layer step by step and work through those edge cases.

## 1. The Contract

From the client's perspective:

```http
POST /v1/charges
Idempotency-Key: 8e03978e-40d5-43e8-bc93-6894a57f9324
Content-Type: application/json

{"amount": 12500, "currency": "cad", "source": "card_tok_9x8y7z"}
```

The server promises:

1. **The first request with a key is executed normally.**
2. **A repeat with the same key and same parameters returns the stored result** of the first, including its status code, without executing again.
3. **A repeat with the same key but different parameters is rejected.** This is almost always a client bug, and silently returning the first result would hide it.
4. **A repeat that arrives while the first is still running** gets a clear "in progress" response, not a second execution.

Keys are scoped to the account (the merchant), so two merchants can't collide, and are kept for a limited time, commonly 24 hours.

## 2. The Naive Version and Why It Fails

The obvious approach is "check, then act":

```go
// Broken: two concurrent requests can both pass the check.
if result, ok := store.Get(key); ok {
    return result
}
result := createCharge(req)
store.Put(key, result)
return result
```

This has two problems.

**Race condition.** Two retries arriving at the same time (common when a client times out and retries quickly, or when a load balancer retries) both find no stored result, and both create a charge.

**Crash window.** If the process crashes after `createCharge` but before `store.Put`, the charge exists but the key doesn't. The next retry creates another charge.

Both problems come from the same root cause: the check, the action and the record aren't atomic. The rest of the design is about closing those gaps.

## 3. Storing Keys

A table in the same database as the resources being created:

```sql
CREATE TABLE idempotency_keys (
    id               BIGSERIAL PRIMARY KEY,
    merchant_id      TEXT        NOT NULL,
    idempotency_key  TEXT        NOT NULL,
    request_method   TEXT        NOT NULL,
    request_path     TEXT        NOT NULL,
    request_hash     BYTEA       NOT NULL,   -- fingerprint of the request body
    recovery_point   TEXT        NOT NULL DEFAULT 'started',
    locked_at        TIMESTAMPTZ,            -- set while a request is executing
    response_code    INT,
    response_body    JSONB,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (merchant_id, idempotency_key)
);
```

Two design decisions are important here.

**Same database as the business data.** That lets us update the key and create the charge in a single transaction. A separate store, like a Redis cache, can't participate in that transaction, which reopens the crash window. Redis can sit in front as an optimization, but the database must be the source of truth.

**The unique constraint does the hard work.** Two concurrent inserts with the same `(merchant_id, idempotency_key)` can't both succeed. The database resolves the race for us, correctly, under any isolation level.

## 4. Claiming a Key

When a request arrives, try to insert the key. Exactly one concurrent request will succeed:

```go
type KeyState struct {
    ID            int64
    RequestHash   []byte
    RecoveryPoint string
    LockActive    bool // locked by a request within the lock timeout
    ResponseCode  *int
    ResponseBody  []byte
}

var (
    ErrKeyInProgress = errors.New("a request with this idempotency key is in progress")
    ErrKeyMismatch   = errors.New("idempotency key reused with different parameters")
)

func (s *Store) Claim(ctx context.Context, merchantID, key string, reqHash []byte) (*KeyState, error) {
    tx, err := s.db.BeginTx(ctx, nil)
    if err != nil {
        return nil, err
    }
    defer tx.Rollback()

    // Insert if new. RETURNING produces a row only if this request inserted it.
    var newID int64
    err = tx.QueryRowContext(ctx, `
        INSERT INTO idempotency_keys
            (merchant_id, idempotency_key, request_method, request_path, request_hash, locked_at)
        VALUES ($1, $2, 'POST', '/v1/charges', $3, now())
        ON CONFLICT (merchant_id, idempotency_key) DO NOTHING
        RETURNING id`,
        merchantID, key, reqHash).Scan(&newID)
    switch {
    case err == nil:
        // We created the key and hold its lock.
        return &KeyState{ID: newID, RequestHash: reqHash, RecoveryPoint: "started"}, tx.Commit()
    case !errors.Is(err, sql.ErrNoRows):
        return nil, err
    }

    // The key already existed. Lock its row so concurrent requests serialize here.
    // Lock age is computed by the database, so app server clocks don't matter.
    var k KeyState
    err = tx.QueryRowContext(ctx, `
        SELECT id, request_hash, recovery_point,
               locked_at IS NOT NULL AND locked_at > now() - interval '90 seconds',
               response_code, response_body
          FROM idempotency_keys
         WHERE merchant_id = $1 AND idempotency_key = $2
           FOR UPDATE`,
        merchantID, key).
        Scan(&k.ID, &k.RequestHash, &k.RecoveryPoint, &k.LockActive, &k.ResponseCode, &k.ResponseBody)
    if err != nil {
        return nil, err
    }

    if !bytes.Equal(k.RequestHash, reqHash) {
        return nil, ErrKeyMismatch
    }

    if k.ResponseCode != nil {
        return &k, tx.Commit() // finished before: caller replays the stored response
    }

    if k.LockActive {
        return nil, ErrKeyInProgress // another request is working on it right now
    }

    // The previous attempt died without finishing. Take over its lock and resume.
    if _, err := tx.ExecContext(ctx,
        `UPDATE idempotency_keys SET locked_at = now() WHERE id = $1`, k.ID); err != nil {
        return nil, err
    }

    return &k, tx.Commit()
}
```

The flow handles every case:

| Situation | Result |
|---|---|
| New key | Inserted and locked; execute the request |
| Key finished, same parameters | Return stored response |
| Key exists, different parameters | `409` / `422`: key reused with different parameters |
| Key locked by an active request | `409`: request in progress, retry later |
| Key locked, but lock is stale | Previous attempt crashed; take over and resume |

### Request fingerprints

The `request_hash` is a hash of the parts of the request that define the operation, typically the method, path and a canonical form of the body. Canonical matters: `{"amount":12500,"currency":"cad"}` and `{"currency":"cad","amount":12500}` are the same request. Hashing raw bytes would treat them as different. Parse the body and hash the fields in a fixed order, or hash a normalized JSON encoding.

## 5. The Hard Part: External Calls

If creating a charge only touched our own database, we could do everything in one transaction: insert the charge, store the response on the key, commit. Atomicity would handle crashes for free.

But creating a charge calls a card network, and **an external call can't be inside a database transaction.** You can't roll back a card authorization by rolling back Postgres. And holding a transaction open during a network call of several hundred milliseconds ties up a connection and holds locks far too long.

So the request becomes a sequence of steps, some local and some external:

```text
1. [local tx]  create charge (pending), recovery_point = 'charge_created'
2. [external]  authorize with the card network
3. [local tx]  record outcome on charge, store response on key, release lock
```

The solution, described well by Brandur Leach in his writing on idempotency at Stripe, is **recovery points**. Each local transaction advances the key's `recovery_point` along with the business changes it makes, atomically. If the process dies at any point, a retry, or a background completer, reads the recovery point and resumes from the last completed step instead of starting over.

```go
func (s *Service) CreateCharge(ctx context.Context, k *KeyState, req ChargeRequest) (Response, error) {
    for {
        switch k.RecoveryPoint {
        case "started":
            // Step 1: local transaction.
            if err := s.store.InTx(ctx, func(tx *sql.Tx) error {
                ch, err := insertPendingCharge(ctx, tx, k.ID, req)
                if err != nil {
                    return err
                }
                return setRecoveryPoint(ctx, tx, k, "charge_created", ch.ID)
            }); err != nil {
                return Response{}, err
            }

        case "charge_created":
            // Step 2: external call. Must itself be idempotent (see below).
            ch, err := s.store.ChargeForKey(ctx, k.ID)
            if err != nil {
                return Response{}, err
            }

            result, err := s.network.Authorize(ctx, AuthorizeRequest{
                Reference: ch.ID, // stable across retries
                Amount:    ch.Amount,
                Currency:  ch.Currency,
                Source:    ch.Source,
            })
            if err != nil && !isDefinitive(err) {
                // Unknown outcome. Leave the key at 'charge_created'.
                // A retry or the completer will call Authorize again
                // with the same reference.
                return Response{}, err
            }

            // Step 3: local transaction recording the outcome and the
            // final response, atomically.
            resp := buildResponse(ch, result, err)
            if err := s.store.InTx(ctx, func(tx *sql.Tx) error {
                if err := recordOutcome(ctx, tx, ch.ID, result, err); err != nil {
                    return err
                }
                return finishKey(ctx, tx, k, resp) // sets response, recovery_point = 'finished', unlocks
            }); err != nil {
                return Response{}, err
            }
            return resp, nil

        case "finished":
            return storedResponse(k), nil
        }
    }
}
```

The crucial detail is step 2. Because a retry can call `Authorize` again after a crash, **the external call must be idempotent too**. Here, we send our own charge ID as a stable reference that the network uses to deduplicate, or that we can use to look up the outcome of a previous attempt. Idempotency has to extend all the way down the chain, or the gap just moves one level deeper.

This is the same principle as in the [timeouts and retries post](/2024/timeouts-and-retries-fundamentals/): an unknown outcome is resolved by asking, using an identifier sent with the original request, never by guessing.

## 6. Which Results to Store

Not every response should be stored against the key.

**Store** results once the operation has actually started executing, whether it succeeded or failed deterministically:

- `200` success: obviously.
- `402` card declined: the network made a decision. Retrying with the same key must return the same decline, not try the card again.
- Business errors that happened after execution began.

**Don't store** (and release the key so it can be retried):

- **Validation errors before any work started**, such as a missing parameter. The client should be able to fix the request and retry with the same key. Some APIs prefer to store these too, for strictness; either way, document it.
- **`409` in-progress responses.** Storing these would make the key permanently return "in progress."
- **Errors where the outcome is unknown.** A 5xx from a network timeout should leave the key at its recovery point, so the next retry resumes rather than replaying an error.

The guiding principle: a stored response must reflect the **final** outcome of the operation. Never store a response that says "we don't know yet."

## 7. Crashed Requests and the Completer

Clients don't always retry. If a request crashes after step 1 and the client gives up, we're left with a pending charge and a locked key.

A background **completer** process handles this:

1. Periodically find keys with `recovery_point != 'finished'` whose lock is older than the lock timeout.
2. Take the lock and resume from the recovery point, exactly as a retry would.
3. If the key is far enough in the past that the client has certainly given up, drive the operation to a safe terminal state: complete it if the external call is known to have succeeded, or cancel or void it if not.

The completer makes the system self-healing. Every operation eventually reaches a terminal state whether or not the client comes back.

## 8. Key Lifetime and Cleanup

Keys can't be kept forever, and they don't need to be. Retries happen within seconds or minutes. A retention period of 24 hours, which is what Stripe uses, covers client retries, queued jobs and most human "let me try that again" scenarios.

A cleanup job deletes finished keys older than the retention period:

```sql
DELETE FROM idempotency_keys
 WHERE created_at < now() - interval '24 hours'
   AND recovery_point = 'finished';
```

On a busy API, delete in batches to avoid long-running transactions and table bloat, or partition the table by day and drop old partitions.

A key used after it has expired is treated as new. That's another reason the downstream calls (step 2) need their own idempotency, keyed on a stable resource ID rather than the client's key.

## 9. Guidance for Clients

Idempotency only works if clients use it correctly. Document this clearly and build it into your SDKs:

- **Generate one key per logical operation, not per attempt.** A new key on every retry defeats the whole mechanism.
- **Derive it from something durable.** For example, generate it when the order is created and store it with the order. Then even if the client process restarts, its retry uses the same key.
- **Use random, high-entropy keys** (UUIDv4 is fine). Never reuse a key for a different operation.
- **Retry on network errors, timeouts, `409` in-progress and 5xx**, with backoff and jitter. Don't retry on 4xx validation errors without fixing the request.
- **Treat a `409` mismatch as a bug** in the client, not something to retry.

## 10. Testing It

Idempotency bugs hide in timing. Tests worth having:

- Same key, sent **concurrently** from many goroutines: exactly one charge.
- Same key, different body: rejected.
- Crash injection after each step: kill the process between step 1 and 2, and between 2 and 3, then retry. Exactly one charge, correct final response.
- Downstream timeout in step 2: retry resumes and the network is called with the same reference.
- Expired key: treated as new, and downstream deduplication still prevents a double charge.

These are worth automating with a fake card network that can be told to succeed, decline, hang or "succeed but drop the response."

## Conclusion

Idempotency keys turn "please don't retry this" into "retry as much as you like":

- **Store keys in the same database as the resource**, enforced by a unique constraint, so races are resolved by the database.
- **Fingerprint requests** and reject reused keys with different parameters.
- **Lock keys** while a request executes; return "in progress" to concurrent duplicates.
- **Use recovery points** to make multi-step operations with external calls resumable.
- **Make external calls idempotent too**, with stable references.
- **Store only final outcomes**, never "unknown."
- **Run a completer** so abandoned requests still reach a terminal state.

It's more machinery than a simple cache lookup. In a system where a duplicate means charging someone twice, it's worth every line.

### What's next?

In Part 3, we'll look at the values these APIs move around:

**Representing Money in Software**

We'll cover why floating point is never acceptable for money, minor units and currency exponents, rounding rules, allocation without losing cents, and currency conversion.

---

*Further reading:*

- [Brandur Leach: Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys)
- [Stripe Blog: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Stripe API Reference: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
- [IETF Draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
