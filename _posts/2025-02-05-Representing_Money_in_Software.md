---
title: "Representing Money in Software"
date: 2025-02-05T19:40:00-05:00
slug: representing-money-in-software
excerpt: "Why floating point is never acceptable for money, minor units and currency exponents, a Money type in Go, rounding modes and when to round, splitting amounts without losing cents, fees in basis points, currency conversion, fractional shares, and serializing amounts safely in JSON and SQL."
categories:
  - backend
tags:
  - payments
  - backend
  - go
  - databases
series: backend-engineering-essentials
series_part: 3
---

{% include series.html %}

Here's a bug that has shipped in more financial software than anyone would like to admit:

```go
a, b := 0.1, 0.2
total := a + b
fmt.Println(total == 0.3) // false
fmt.Println(total)        // 0.30000000000000004
```

(The variables matter: Go evaluates constant expressions like `0.1 + 0.2` exactly at compile time, which hides the problem. Real amounts come from variables, and that's where it bites.)

On its own it looks harmless. Spread across millions of transactions, fees, currency conversions and interest calculations, it becomes reconciliation reports that are off by a few cents, ledgers that don't balance, and an auditor asking where the money went.

Money looks like a number. It isn't, quite. It has a currency, a fixed precision that depends on that currency, rules about rounding that are sometimes set by regulation, and an absolute requirement that it never appears or disappears. In this post we'll go through how to represent and compute with money correctly.

## 1. Never Use Floating Point

Binary floating-point numbers (`float32`, `float64`, JavaScript's `Number`) represent values as binary fractions. Most decimal fractions, including 0.1, have no exact binary representation, just as 1/3 has no exact decimal representation. Each value is stored as the nearest representable approximation, and arithmetic on approximations accumulates error.

```go
var balance float64
for i := 0; i < 1_000_000; i++ {
    balance += 0.10
}
fmt.Printf("%.10f\n", balance) // 100000.0000013329, not 100000
```

A million ten-cent transactions, and the total is wrong. Rounding the final display would hide it, but the stored value is still wrong, and comparisons like `balance >= price` can give the wrong answer at exactly the boundary that matters.

There's no safe way to use floats for money. The two correct options are **integers in minor units** and **decimal types**.

## 2. Integers in Minor Units

The most common approach in payment systems: store amounts as integers in the currency's smallest unit.

```text
$125.00 CAD   →  12500   (cents)
€9.99 EUR     →  999     (cents)
¥1,500 JPY    →  1500    (yen has no minor unit)
```

Integer arithmetic is exact, fast and supported everywhere. A signed 64-bit integer holds values up to about 9.2 × 10¹⁸ minor units, or roughly 92 quadrillion dollars, which is enough for any single amount you'll handle.

### Currency exponents

The catch is that "minor unit" means different things in different currencies. ISO 4217 defines each currency's **exponent**: the number of decimal places in its minor unit.

| Currency | Exponent | 1 major unit in minor units |
|---|---|---|
| USD, CAD, EUR | 2 | 100 |
| JPY, KRW | 0 | 1 |
| BHD, KWD, JOD | 3 | 1,000 |

So `12500` means $125.00 in CAD, ¥12,500 in JPY, and 12.500 dinars in KWD. **An amount without its currency is meaningless**, and code that assumes every currency has two decimal places will eventually overcharge a Japanese customer by 100x or undercharge a Kuwaiti one by 10x.

Always store and pass the currency alongside the amount, and look up the exponent from a table rather than hardcoding `/ 100`.

## 3. A Money Type

In Go, a small type makes the right thing easy and the wrong thing hard:

```go
type Currency struct {
    Code     string // ISO 4217, e.g. "CAD"
    Exponent int    // minor unit decimal places
}

var (
    CAD = Currency{"CAD", 2}
    USD = Currency{"USD", 2}
    JPY = Currency{"JPY", 0}
    KWD = Currency{"KWD", 3}
)

type Money struct {
    Amount   int64 // minor units
    Currency Currency
}

var ErrCurrencyMismatch = errors.New("currency mismatch")

func (m Money) Add(o Money) (Money, error) {
    if m.Currency != o.Currency {
        return Money{}, ErrCurrencyMismatch
    }
    sum := m.Amount + o.Amount
    if (o.Amount > 0 && sum < m.Amount) || (o.Amount < 0 && sum > m.Amount) {
        return Money{}, errors.New("amount overflow")
    }
    return Money{sum, m.Currency}, nil
}

func (m Money) String() string {
    if m.Currency.Exponent == 0 {
        return fmt.Sprintf("%d %s", m.Amount, m.Currency.Code)
    }
    div := int64(math.Pow10(m.Currency.Exponent))
    sign := ""
    a := m.Amount
    if a < 0 {
        sign, a = "-", -a
    }
    return fmt.Sprintf("%s%d.%0*d %s", sign, a/div, m.Currency.Exponent, a%div, m.Currency.Code)
}
```

Key properties:

- **Adding different currencies is an error,** not a silent bug. `$10 + ¥10` isn't $20.
- **Overflow is checked.** Unlikely for a single amount, but sums over large datasets can surprise you.
- **Formatting uses the currency's exponent,** so JPY never shows decimals and KWD shows three.
- **Money is a value type.** No pointers, no shared mutation.

A production version would also include subtraction, comparison, negation and parsing, with the same rules. The important thing is that raw `int64` amounts don't travel around the codebase on their own.

## 4. Rounding

Integers are exact for addition and subtraction. Multiplication and division, needed for fees, interest, taxes and conversion, produce fractions of a minor unit that must be rounded.

### Rounding modes

| Mode | 2.5 → | 3.5 → | -2.5 → | Notes |
|---|---|---|---|---|
| Half up (away from zero) | 3 | 4 | -3 | What most people learned in school |
| Half even (banker's) | 2 | 4 | -2 | Rounds ties to the nearest even digit |
| Down (truncate) | 2 | 3 | -2 | Toward zero |
| Floor | 2 | 3 | -3 | Toward negative infinity |
| Ceiling | 3 | 4 | -2 | Toward positive infinity |

**Half even** is common in financial systems because it's unbiased: over many operations, ties round up and down equally often, so systematic error doesn't accumulate. Half up always rounds ties the same way, which over millions of fee calculations biases totals in one direction.

The right mode is sometimes not your choice. Tax authorities, card networks and regulators often specify rounding rules. Interest calculations may require a particular mode by contract. Make the mode explicit in code rather than relying on whatever a library does by default.

### When to round

Just as important as how: **round as late as possible, and once.**

Suppose a fee is 2.9% of each line item, and an order has three items of $3.33:

```text
Round per line:  3.33 × 2.9% = 0.09657 → 0.10, three times = 0.30
Round on total:  9.99 × 2.9% = 0.28971 → 0.29
```

One cent difference on one order. Across millions of orders, a lot of cents. Neither answer is wrong in principle, but they're different, and the business has to choose one and apply it consistently. The usual choice is to compute on the most aggregated amount the rules allow and round once.

## 5. Fees in Basis Points

Percentages are often expressed in **basis points** (bps): 1 bps = 0.01%. A 2.9% fee is 290 bps. Representing rates as integer basis points keeps the rate exact too:

```go
// ApplyBps returns amount × bps / 10,000, rounded half to even.
func ApplyBps(amount int64, bps int64) int64 {
    return divRoundHalfEven(amount*bps, 10_000)
}

// divRoundHalfEven divides n by d (d > 0), rounding ties to the nearest even result.
func divRoundHalfEven(n, d int64) int64 {
    q, r := n/d, n%d
    if r < 0 { // normalize so that the remainder is non-negative
        q, r = q-1, r+d
    }
    switch twice := 2 * r; {
    case twice > d:
        q++
    case twice == d && q%2 != 0:
        q++
    }
    return q
}
```

```go
ApplyBps(12500, 290) // 2.9% of $125.00 = 362.5 cents → 362 (half even)
ApplyBps(12700, 290) // 2.9% of $127.00 = 368.3 cents → 368
```

Fees with a fixed component as well, like "2.9% + 30¢", are computed as `ApplyBps(amount, 290) + 30`, with the rounding applied only to the percentage part.

If rates need more precision than basis points, use a finer unit (hundredths of a basis point) or a decimal type, but keep the rate exact.

## 6. Splitting Without Losing Cents

Dividing money is where cents most often disappear.

Split $100.00 three ways:

```text
10000 / 3 = 3333 remainder 1
3333 + 3333 + 3333 = 9999   ← one cent missing
```

Rounding each share doesn't help; it either loses a cent or creates one. The fix is to **allocate the remainder** explicitly so the parts always sum to the whole:

```go
// Allocate splits amount into parts proportional to ratios.
// The parts always sum exactly to amount.
func Allocate(amount int64, ratios []int64) []int64 {
    var total int64
    for _, r := range ratios {
        total += r
    }

    parts := make([]int64, len(ratios))
    var allocated int64
    for i, r := range ratios {
        parts[i] = amount * r / total
        allocated += parts[i]
    }

    // Distribute leftover minor units one at a time.
    for i := 0; allocated < amount; i = (i + 1) % len(parts) {
        parts[i]++
        allocated++
    }
    return parts
}
```

```go
Allocate(10000, []int64{1, 1, 1})  // [3334 3333 3333]
Allocate(10000, []int64{70, 30})   // [7000 3000]
Allocate(1001,  []int64{50, 50})   // [501 500]
```

This sketch assumes a non-negative amount and positive ratios; a production version handles refunds (negative amounts) and distributes the remainder by largest fractional part rather than round-robin, which is fairer for uneven ratios.

This pattern shows up everywhere: splitting a payment between a marketplace and its sellers, allocating a refund across line items, distributing a dividend across fractional share holders. **The invariant is always that the parts sum exactly to the total.** Test that invariant directly, with property-based tests over random amounts and ratios.

## 7. Currency Conversion

Conversion multiplies by an exchange rate, which is a decimal with many digits (`1 USD = 1.43512 CAD`). A few rules keep it sound:

- **Represent rates exactly,** as a decimal type or as a scaled integer (for example, rate × 10⁸), never as a float.
- **Convert, then round once,** into the target currency's exponent, using a defined rounding mode.
- **Record the rate you used,** its source and its timestamp, alongside the converted amount. When someone asks in six months why a customer was charged 143.51 CAD, you need to be able to answer.
- **Never convert back and forth.** USD → CAD → USD doesn't return the original amount after rounding. Keep the original amount and currency as the source of truth.
- **Be clear about the spread.** If you add a margin to the market rate, make it an explicit, recorded component, not something baked silently into the rate.

Exponents matter here too: converting 1,000 JPY (exponent 0) to USD (exponent 2) must account for both exponents, not just multiply integers.

## 8. Fractional Quantities: Shares and Prices

Brokerages add another dimension. Amounts of cash use the currency's minor unit, but **quantities** of securities and **prices** often need more precision:

- Fractional share trading means quantities like 0.004721 shares.
- Stock prices can be quoted in sub-penny increments for some instruments, and crypto prices may have eight or more decimal places.
- The cash value of a trade (quantity × price) must then be rounded to the currency's minor unit.

The common approach is to give each kind of value its own fixed scale:

```text
Cash:      int64, minor units (cents)
Quantity:  int64, scaled by 10^6 (micro-shares)   or a decimal type
Price:     int64, scaled by 10^4                  or a decimal type
```

and to define exactly where rounding happens, for example when computing the cash amount of a fill, with the rounding mode documented. At this point, many teams switch to a well-tested arbitrary-precision decimal type for intermediate calculations, then round once into integer minor units for anything stored as cash.

## 9. Storing and Serializing Money

### In the database

Two good options:

- **`BIGINT` minor units plus a currency column.** Simple, fast, unambiguous, as long as the application always applies the right exponent.
- **`NUMERIC` / `DECIMAL`** with explicit precision and scale. Exact decimal arithmetic in SQL, useful for reporting and for values like rates and fractional quantities that don't fit minor units.

Never use `FLOAT`, `REAL` or `DOUBLE PRECISION` for money. And always store the currency, even if you only support one today. Adding a second currency later to a schema that assumed one is a painful migration.

### In JSON

JSON numbers are often parsed as 64-bit floats, notably in JavaScript, where integers above 2⁵³ lose precision. For minor-unit integers in normal ranges this is fine, which is why `{"amount": 12500, "currency": "cad"}` is a common API format.

For decimal values (rates, prices, quantities), use **strings**:

```json
{
  "amount": 12500,
  "currency": "cad",
  "exchange_rate": "1.43512",
  "quantity": "0.004721"
}
```

A string can't be silently rounded by a JSON parser. The client parses it into its own decimal type.

## 10. Testing Money Code

Money code deserves stronger testing than most:

- **Invariant tests:** allocations always sum to the total; a debit and credit always net to zero; conversions record their rate.
- **Edge currencies:** test with JPY (exponent 0) and KWD (exponent 3), not just USD.
- **Rounding boundaries:** exact ties (x.5), negative amounts, very small and very large values.
- **Property-based tests:** generate random amounts and ratios and check invariants hold, rather than relying on a few hand-picked examples.
- **Reconciliation in production:** totals computed one way (sum of ledger entries) compared against totals computed another (stored balances). Discrepancies of a single cent are bugs, and worth investigating.

## Conclusion

Representing money correctly comes down to a few rules:

- **Never use floating point.**
- **Use integers in minor units, or a decimal type,** and always carry the currency.
- **Respect currency exponents;** not every currency has two decimal places.
- **Choose rounding modes deliberately,** round late and round once.
- **Allocate remainders** so that parts always sum to the whole.
- **Record conversion rates** and keep the original amount as the source of truth.
- **Serialize decimals as strings** and store money in exact types.

None of this is complicated. It just has to be done consistently, everywhere, because the cost of a single cent going missing isn't the cent. It's the time spent finding out where it went.

### What's next?

In Part 4, we'll go back to API design, to a problem every list endpoint eventually hits:

**Pagination at Scale: Offset vs Cursor**

We'll see why `OFFSET` gets slower and skips rows under concurrent writes, and how keyset pagination with opaque cursors fixes both.

---

*Further reading:*

- [ISO 4217 Currency Codes and Minor Units](https://www.iso.org/iso-4217-currency-codes.html)
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
- [Stripe Documentation: Zero-decimal and Three-decimal Currencies](https://docs.stripe.com/currencies)
- [Martin Fowler: Money Pattern](https://martinfowler.com/eaaCatalog/money.html)
