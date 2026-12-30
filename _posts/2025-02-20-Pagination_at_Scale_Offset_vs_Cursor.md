---
title: "Pagination at Scale: Offset vs Cursor"
date: 2025-02-20T20:50:00-05:00
slug: pagination-at-scale-offset-vs-cursor
excerpt: "Why OFFSET pagination gets slower with every page and silently skips or duplicates rows under concurrent writes, how keyset pagination with a tie-breaker fixes both, and how to design opaque cursors, page limits, filters and totals for a transactions API that merchants reconcile against."
categories:
  - backend
tags:
  - api-design
  - databases
  - postgres
  - performance
  - go
series: backend-engineering-essentials
series_part: 4
---

{% include series.html %}

A merchant runs a nightly job that pages through yesterday's charges to reconcile them against their order system. It works for months. Then, on their busiest day of the year, the reconciliation reports twelve charges missing. The charges exist. The API returned them... just not to the job.

The cause was pagination. The job used `?page=N`, and while it was paging, new charges kept arriving. Each new charge shifted every older charge down by one position, so items at page boundaries slid from one page to the next between requests. Some were returned twice, and some never at all.

Every list endpoint eventually needs pagination, and the most obvious implementation, `LIMIT` and `OFFSET`, has two serious problems: it gets slower with every page, and it isn't stable under concurrent writes. In this post we'll look at why, and at keyset (cursor) pagination, which fixes both.

## 1. Offset Pagination

The classic approach:

```http
GET /v1/charges?limit=100&page=3
```

```sql
SELECT * FROM charges
 WHERE merchant_id = $1
 ORDER BY created_at DESC
 LIMIT 100 OFFSET 200;
```

It's simple, it supports jumping to any page, and it maps directly to "page 3 of 47" in a UI. For small, rarely changing datasets, it's fine.

At scale, it breaks in two ways.

## 2. Problem One: Offset Gets Slower

The database can't jump directly to row 200,000. It has to find and **discard** the first 200,000 rows matching the query, then return the next 100.

Even with a perfect index on `(merchant_id, created_at)`, the database walks 200,100 index entries to return 100 rows. The cost of a page grows linearly with its depth:

```text
Page 1      (OFFSET 0):        reads ~100 rows       ~1 ms
Page 100    (OFFSET 9,900):    reads ~10,000 rows    ~15 ms
Page 10,000 (OFFSET 999,900):  reads ~1,000,000 rows ~1.5 s
```

A merchant exporting all their charges by paging through them makes the total work quadratic: each page re-reads everything before it. A large merchant with a few million charges can generate enough load to affect everyone else on the same database.

## 3. Problem Two: Offset Isn't Stable

Offsets are positions, and positions shift when data changes.

Suppose a client is listing charges newest first, 3 per page:

```text
Request page 1:  [C10, C9, C8]
-- New charge C11 is created --
Request page 2:  OFFSET 3 → [C8, C7, C6]    ← C8 returned twice
```

Deletes (or rows leaving a filter, like a charge moving from `pending` to `succeeded` while you list pending charges) cause the opposite:

```text
Request page 1:  [C10, C9, C8]
-- C9 is deleted, or no longer matches the filter --
Request page 2:  OFFSET 3 → [C6, C5, C4]    ← C7 skipped entirely
```

For a UI, an occasional duplicate is a cosmetic glitch. For a reconciliation job, a skipped charge is a missing payment. Clients can't fix this on their side; the API has to.

## 4. Keyset Pagination

Instead of saying "skip N rows," keyset pagination says "**give me rows after this one**." The position is defined by the values of the last row seen, not by a count.

```sql
-- First page
SELECT * FROM charges
 WHERE merchant_id = $1
 ORDER BY created_at DESC, id DESC
 LIMIT 100;

-- Next page: rows strictly after the last one we returned
SELECT * FROM charges
 WHERE merchant_id = $1
   AND (created_at, id) < ($2, $3)   -- last row's created_at and id
 ORDER BY created_at DESC, id DESC
 LIMIT 100;
```

With an index on `(merchant_id, created_at DESC, id DESC)`, the database seeks directly to the position after the last row and reads exactly the next 100. **Every page costs the same**, whether it's the first or the ten-thousandth.

And it's stable:

- A new charge inserted at the top doesn't affect "rows older than C8."
- A deleted charge simply isn't there; the next row after the cursor is still returned.

No duplicates, no skips caused by concurrent inserts or deletes.

### The tie-breaker

The `id` in the sort order isn't optional. `created_at` alone isn't unique: two charges created in the same microsecond, or a batch import with identical timestamps, would make "rows after this timestamp" ambiguous. Rows with the same timestamp as the cursor could be skipped or repeated.

Adding a unique column as the last sort key makes the order **total**: every row has exactly one position. Postgres supports the row-value comparison `(created_at, id) < ($2, $3)` directly and can use a composite index for it. In databases that don't optimize row comparisons well, the equivalent is:

```sql
WHERE created_at < $2
   OR (created_at = $2 AND id < $3)
```

## 5. Opaque Cursors

Don't make clients send `created_at` and `id` themselves. Encode the position into an **opaque cursor** that clients pass back unchanged.

```http
GET /v1/charges?limit=100
```

```json
{
  "data": [ ... 100 charges ... ],
  "has_more": true,
  "next_cursor": "eyJ2IjoxLCJ0IjoiMjAyNS0wMi0yMFQxNDoxMjowOS4xMjNaIiwiaWQiOiJjaF8zTnpLOHEifQ"
}
```

```http
GET /v1/charges?limit=100&cursor=eyJ2IjoxLCJ0Ijoi...
```

Opaque cursors give you freedom to change the implementation: a different sort key, extra fields, or a different encoding, without changing the API. Clients only need to know "pass this back to get the next page."

A simple implementation in Go:

```go
type cursor struct {
    Version   int       `json:"v"`
    CreatedAt time.Time `json:"t"`
    ID        string    `json:"id"`
}

func encodeCursor(c cursor) string {
    b, _ := json.Marshal(c)
    return base64.RawURLEncoding.EncodeToString(b)
}

func decodeCursor(s string) (cursor, error) {
    b, err := base64.RawURLEncoding.DecodeString(s)
    if err != nil {
        return cursor{}, errInvalidCursor
    }
    var c cursor
    if err := json.Unmarshal(b, &c); err != nil || c.Version != 1 {
        return cursor{}, errInvalidCursor
    }
    return c, nil
}

func (s *Store) ListCharges(ctx context.Context, merchantID string, limit int, after *cursor) ([]Charge, *cursor, error) {
    query := `
        SELECT id, created_at, amount, currency, status
          FROM charges
         WHERE merchant_id = $1`
    args := []any{merchantID}

    if after != nil {
        query += ` AND (created_at, id) < ($2, $3)`
        args = append(args, after.CreatedAt, after.ID)
    }

    // Fetch one extra row to know whether another page exists.
    query += fmt.Sprintf(` ORDER BY created_at DESC, id DESC LIMIT %d`, limit+1)

    rows, err := s.db.QueryContext(ctx, query, args...)
    if err != nil {
        return nil, nil, err
    }
    defer rows.Close()

    var charges []Charge
    for rows.Next() {
        var c Charge
        if err := rows.Scan(&c.ID, &c.CreatedAt, &c.Amount, &c.Currency, &c.Status); err != nil {
            return nil, nil, err
        }
        charges = append(charges, c)
    }
    if err := rows.Err(); err != nil {
        return nil, nil, err
    }

    if len(charges) <= limit {
        return charges, nil, nil // no more pages
    }

    charges = charges[:limit]
    last := charges[limit-1]
    return charges, &cursor{Version: 1, CreatedAt: last.CreatedAt, ID: last.ID}, nil
}
```

`limit` is validated by the caller (an integer between 1 and the maximum), which is what makes it safe to format into the query.

A few details worth calling out:

- **The `limit + 1` trick** tells you whether there's another page without a separate count query.
- **The version field** lets you change the cursor format later and reject or migrate old cursors cleanly.
- **Invalid cursors return a `400`,** not a `500` or an empty page.

Base64 isn't encryption. Clients can decode and tamper with cursors. That's usually fine, because the query is still scoped to the authenticated merchant, so a tampered cursor can only reach the merchant's own data. If cursors contain anything sensitive, or you need to prevent tampering, sign them with an HMAC or encrypt them.

### Filters belong in the cursor too

If a client lists `?status=succeeded` and then passes the cursor with `?status=failed`, the results are meaningless. Either encode the filters in the cursor and ignore (or reject) mismatched query parameters, or validate that the filters match. Stripe-style APIs often use the object ID itself as the cursor (`starting_after=ch_3NzK8q`), which works when the server can look up that object's sort values, and requires the client to repeat the same filters.

## 6. What You Give Up

Keyset pagination isn't free.

**No random access.** There's no efficient "jump to page 37." You can only move forward (and backward, with a reversed query). For APIs and infinite-scroll UIs, that's fine. For admin UIs that genuinely need page numbers, offset pagination over a bounded result set may still be the right call.

**Sort keys must be indexable and stable.** Keyset pagination works best on immutable columns like `created_at` and `id`. Sorting by a mutable field, like `amount` or `updated_at`, means a row can change position between requests: an item updated while you're paging might be seen twice or not at all. If you must paginate by `updated_at` (common for "sync everything that changed since X" APIs), be explicit that clients may see an item more than once and should deduplicate by ID.

**Every sort order needs its own index.** Supporting sorting by five different columns means five composite indexes, each with the tie-breaker. Limit the sort options you offer.

**It's not a snapshot.** Keyset pagination is stable against inserts and deletes, but it doesn't give a consistent snapshot of the whole dataset. Rows changed after you passed them won't be revisited. For most use cases, that's acceptable. For exports that need a point-in-time view, see below.

## 7. Totals

"Showing 1–100 of 48,213" is a common UI request. A `COUNT(*)` over a large filtered set can be as expensive as the offset problem itself, especially in Postgres, where counting requires visiting rows to check visibility.

Options:

- **Don't return totals by default.** `has_more` is enough for most clients. Offer a separate, explicitly expensive count endpoint if needed.
- **Return an estimate** for large sets (Postgres can provide one from the query planner's statistics), clearly labelled as approximate.
- **Cap the count:** "10,000+" instead of an exact number beyond a threshold.
- **Maintain counters** for the specific totals that matter, updated alongside writes.

## 8. Page Size Limits

Always enforce limits:

- **A sensible default** (for example 10 or 25) when the client doesn't specify one.
- **A maximum** (for example 100). Requests above it are either capped or rejected; whichever you choose, document it.
- **The response tells the client what happened.** If you cap silently, `has_more` and the cursor still lead to the remaining data.

A missing maximum is an incident waiting to happen: someone requests `limit=1000000`, and a single API call tries to serialize a million rows into memory.

## 9. Bulk Export Is a Different Problem

Paginating through millions of records via an API is slow for the client and expensive for you, even with keyset pagination. If merchants regularly need everything, such as all charges for a month for reconciliation, give them a different tool:

- **Asynchronous exports:** the client requests an export, a background job writes a file (CSV or Parquet) from a read replica or a consistent snapshot, and the client downloads it when ready.
- **Event streams or webhooks** for incremental sync, so clients never need to re-list everything.
- **Scheduled reports** delivered to object storage.

A reconciliation job that reads a single settled-day report is both cheaper for you and more reliable for the merchant than one that pages through a live API while it changes underneath.

## Conclusion

Pagination looks like a small API detail and has outsized effects on performance and correctness:

- **Offset pagination** reads and discards every skipped row, so it slows down with depth, and it duplicates or skips rows when data changes.
- **Keyset pagination** seeks directly to the next position: constant cost per page, stable under inserts and deletes.
- **Always include a unique tie-breaker** in the sort order, and index it.
- **Use opaque, versioned cursors,** with filters bound to them.
- **Avoid exact totals** on large sets, and **enforce page size limits.**
- **Offer exports** for bulk access instead of making clients page through everything.

For any API that clients use to reconcile money, stable pagination isn't a nicety. A skipped row is a missing payment.

### What's next?

In Part 5, we'll look at what happens when concurrent requests touch the same data:

**Transaction Isolation Levels in Practice**

We'll walk through read committed, repeatable read and serializable with the anomalies each allows, including lost updates and write skew, using examples from account balances and order books.

---

*Further reading:*

- [Use The Index, Luke: Paging Through Results](https://use-the-index-luke.com/no-offset)
- [Markus Winand: Pagination Done the PostgreSQL Way](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way)
- [Stripe API Reference: Pagination](https://docs.stripe.com/api/pagination)
- [PostgreSQL Documentation: Row Constructor Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)
