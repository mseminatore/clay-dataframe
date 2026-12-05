# Series

[← Back to the README](../README.md) · [DataFrame](dataframe.md) · [Groups and random numbers](groups.md) · [Guide](guide.md) · [Coming from pandas](coming-from-pandas.md)

A `Series` is one column of values: an Array with a name and a dtype. Every column of a
DataFrame is a Series (`df col("age")`), and you can make your own.

Every method returns a new Series (or a value) and leaves the receiver as it was. `nil` marks a
missing value: reductions skip it, arithmetic passes it through, comparisons treat it as false.

Examples on these pages leave out `import("dataframe")`. A line ending in `// => value` shows
what the expression gives, as `println` would print it.

- [Making a Series](#making-a-series)
- [Types](#types)
- [Reading values](#reading-values)
- [Arithmetic](#arithmetic)
- [Comparisons and masks](#comparisons-and-masks)
- [Missing values](#missing-values)
- [Transforming](#transforming)
- [Strings](#strings)
- [Order and counting](#order-and-counting)
- [Running values](#running-values)
- [Summaries](#summaries)
- [Printing](#printing)
- [Helpers on the prototype](#helpers-on-the-prototype)

## Making a Series

### `Series new(data, name)`

`data` is an Array, a Range or another Series; `name` is optional. The values are copied, so
changing the Array later doesn't change the Series. Made from another Series without a name, the
new one takes that Series' name. Anything else raises.

```clay
s = Series new([3, 1, nil, 4], "x")
s name                         // => x
s size                         // => 4
Series new(1..3) toArray       // => [1, 2, 3]
Series new() size              // => 0
```

## Types

### `dtype`

What the values are, worked out from them when the Series is made (`nil`s are ignored):

| dtype | When |
|-------|------|
| `"int"` | every value is an integer |
| `"float"` | every value is a number and at least one is a float (`3.0` counts) |
| `"string"` | every value is a String |
| `"bool"` | every value is `true` or `false` |
| `"object"` | a mix of the above, or other objects |
| `"nil"` | no values, or only `nil` |

```clay
Series new([1, 2, nil]) dtype     // => int
Series new([1, 2.5]) dtype        // => float
Series new(["a", 1]) dtype        // => object
Series new([nil]) dtype           // => nil
```

Numbers in Clay are 62-bit integers or **32-bit** floats, so float results carry about 7
significant digits (`2.6666667`). An Array prints a whole float without its `.0` (`[0, 0.5]`),
while a Series or DataFrame shows it (`0.0`).

### `isNumeric`

`true` for an `"int"` or `"float"` Series.

### `cast(type)`

The values converted to `"int"`, `"float"`, `"string"` or `"bool"`; `nil` stays `nil`.

- To `"int"`: floats are truncated, `true`/`false` become 1/0, Strings are parsed (`" 2 "` works,
  `"2.7"` gives 2).
- To `"float"`: numbers, booleans and numeric Strings.
- To `"bool"`: numbers are `true` unless 0; Strings `true`, `yes`, `1` and `false`, `no`, `0`, `""`
  (any case, trimmed).
- To `"string"`: `toString` of each value.

A value that can't be converted raises, naming it.

```clay
Series new(["1", " 2 ", nil]) cast("int") toArray     // => [1, 2, nil]
Series new(["yes", "0"]) cast("bool") toArray          // => [true, false]
Series new([1, 2.5]) cast("string") toArray            // => [1, 2.5]
```

## Reading values

| Method | Gives |
|--------|-------|
| `name` | the name, or `nil` |
| `size`, `length` | the number of values, `nil`s included |
| `at(i)` | the value at `i`; negative counts from the end; out of range gives `nil` |
| `first`, `last` | `at(0)`, `at(-1)` |
| `toArray` | the values as a new Array |
| `each { \|value, index\| ... }` | runs the block for each value; returns the Series |
| `take(indices)` | a Series of the values at those indices, in that order (an index out of range raises) |
| `slice(start, stop)` | the values from `start` up to, not including, `stop` (default: the end); out-of-range bounds are clamped |
| `head(n)`, `tail(n)` | the first or last `n` values (default 5) |
| `rename(name)` | the same values under another name |
| `==` | `true` when the other is a Series with the same values in the same order (names aren't compared) |

```clay
s = Series new([10, 20, 30, 40], "v")
s at(-1)                       // => 40
s at(9)                        // => nil
s take([3, 0]) toArray         // => [40, 10]
s slice(1, 3) toArray          // => [20, 30]
s tail(2) toArray              // => [30, 40]
s == Series new([10, 20, 30, 40])   // => true
```

`==` compares the whole Series, so it can be used in conditions and tests. For elementwise
equality use [`eq`](#comparisons-and-masks).

## Arithmetic

`+`, `-`, `*`, `/`, `%` work elementwise. The other side is a Series or Array of the same length
(otherwise a length mismatch raises), or one value used for every element. A `nil` on either side
gives `nil`. The result keeps the left side's name.

```clay
a = Series new([1, 2, nil, 4], "a")
(a + 1) toArray                          // => [2, 3, nil, 5]
(a * Series new([10, 20, 30, 40])) toArray   // => [10, 40, nil, 160]
(Series new(["a", "b"]) + "!") toArray   // => [a!, b!]
```

### `/` and `intDiv(other)`

`/` always divides as floats, as pandas does: `7 / 2` is `3.5`. `intDiv` divides as Clay's
integers do, truncating toward zero.

```clay
s = Series new([10, 7])
(s / 4) toArray            // => [2.5, 1.75]
(s intDiv(4)) toArray      // => [2, 1]
```

### `-s` (`negated`), `abs`, `round(digits)`

`round` with no digits gives integers; `round(2)` gives floats with two decimals.

```clay
s = Series new([1.4, -2.6, nil])
(-s) toArray               // => [-1.4, 2.6, nil]
s abs toArray              // => [1.4, 2.6, nil]
s round toArray            // => [1, -3, nil]
```

## Comparisons and masks

`<`, `>`, `<=`, `>=` (also written `lt`, `gt`, `le`, `ge`) and `eq`, `ne` compare elementwise and
give a `"bool"` Series, a *mask*. The other side is a value, an Array or a Series. A `nil` on
either side gives `false`, except for `ne`, which gives `true`.

Numbers compare by value, Strings byte by byte (upper case before lower case), `false` before
`true`. Comparing a number with a String raises.

```clay
s = Series new([5, 1, nil, 9])
(s > 4) toArray            // => [true, false, false, true]
(s le(5)) toArray          // => [true, true, false, false]
(s eq(1)) toArray          // => [false, true, false, false]
(s ne(1)) toArray          // => [true, false, true, true]
(Series new(["pear", "fig"]) < "g") toArray   // => [false, true]
```

The comparison operators need Clay 0.3.16 or later. Equality is `eq` / `ne` because `==` compares
whole Series.

### `&`, `|`, `!`

Combine masks elementwise; `nil` counts as `false`. `&` and `|` bind tighter than the
comparisons, so put each comparison in parentheses.

```clay
s = Series new([5, 1, nil, 9])
((s > 2) & (s < 9)) toArray        // => [true, false, false, false]
((s eq(1)) | (s eq(9))) toArray    // => [false, true, false, true]
(!(s > 4)) toArray                 // => [false, true, true, false]
```

### `between(lo, hi)`, `isIn(values)`

`between` is inclusive at both ends. `isIn` takes an Array, Range or Series; `3` matches `3.0`.
`nil` gives `false` for both.

```clay
s = Series new([5, 1, nil, 9])
(s between(1, 5)) toArray          // => [true, true, false, false]
(s isIn([9, 5])) toArray           // => [true, false, false, true]
```

Masks select rows with [`DataFrame where`](dataframe.md#wheremask), and their `sum` counts the
`true`s.

## Missing values

| Method | Gives |
|--------|-------|
| `isNil`, `notNil` | a mask of where the values are (not) `nil` |
| `count` | the number of values that aren't `nil` |
| `nilCount` | the number that are |
| `fillNil(value)` | `nil`s replaced with `value` |
| `fillNil(#{strategy: s})` | `nil`s replaced with the `mean`, `median` or `mode` of the other values (`mean` and `median` need a numeric Series); all `nil` stays all `nil` |
| `fillNil(#{method: m})` | `"forward"`: each `nil` takes the last value before it; `"backward"`: the next value after it; `"linear"`: the point on a straight line between the values before and after (numbers only). A `nil` with no such value stays `nil`. `limit: n` fills at most `n` `nil`s in a row |
| `interpolate(opts)` | `fillNil(#{method: "linear"})`, with `opts`' `limit` |
| `dropNil` | the Series without its `nil`s (shorter) |
| `replace(old, new)` | every value equal to `old` replaced with `new`; `replace(0, nil)` marks zeros as missing, `replace(nil, x)` is `fillNil(x)` |

```clay
s = Series new([1, nil, 3, 0])
s nilCount                         // => 1
s fillNil(0) toArray               // => [1, 0, 3, 0]
s fillNil(#{strategy: "median"}) toArray   // => [1, 1, 3, 0]
s fillNil(#{method: "forward"}) toArray    // => [1, 1, 3, 0]
s fillNil(#{method: "backward"}) toArray   // => [1, 3, 3, 0]
s interpolate toArray                      // => [1, 2, 3, 0]
Series new([0, nil, nil, nil, 8]) interpolate(#{limit: 2}) toArray   // => [0, 2, 4, nil, 8]
s dropNil toArray                  // => [1, 3, 0]
s replace(0, nil) toArray          // => [1, nil, 3, nil]
```

## Transforming

### `map { |value| ... }`

A Series of the block's results. The block isn't called for `nil`, which stays `nil`. The dtype is
worked out from the results.

```clay
s = Series new([1, nil, 3])
(s map { |v| v * 10 }) toArray     // => [10, nil, 30]
(s map { |v| "n" + v toString }) dtype   // => string
```

## Strings

`s str` gives a Series's string methods, the way pandas' `.str` does: `s str lower` is each value
in lower case. A `nil` stays `nil`, and in a mask counts as `false`. Any other value that isn't a
String raises: `cast("string")` first. Each method gives a new Series with the same name.

| Method | Gives |
|--------|-------|
| `lower`, `upper`, `capitalize` | the strings in lower case, upper case, or with the first character in upper case |
| `trim`, `trimLeft`, `trimRight` | the strings without spaces, tabs and line ends at both ends, the start or the end |
| `replace(old, new)` | every `old` inside each string replaced with `new` |
| `padLeft(n, ch)`, `padRight(n, ch)` | the strings made `n` characters long with `ch` (default a space) before or after |
| `slice(start, end)` | the characters from `start` up to `end` (not included); negative positions count from the end, `end` left out runs to the end |
| `extract(pattern)` | the part that matches the regular expression, `nil` where none does |
| `length` | an int Series of the lengths |
| `count(sub)` | an int Series: how often `sub` appears, not overlapping |
| `contains(sub)`, `startsWith(s)`, `endsWith(s)` | a mask |
| `matches(pattern)` | a mask: the regular expression matches somewhere (anchor with `^` and `$`) |
| `isEmpty` | a mask of the empty strings |
| `split(sep)` | a Series of Arrays, the parts of each string (dtype `object`) |
| `get(i)` | item `i` of each value: a character of a string, or an element of an Array from `split`; negative counts from the end; `nil` out of range |
| `join(sep)` | each Array of strings joined with `sep` between |

```clay
names = Series new(["  Ada Lovelace", "alan turing", nil], "who")
names str trim str length toArray            // => [12, 11, nil]
(names str contains("an")) toArray           // => [false, true, false]
(names str trim str split(" ")) str get(-1) toArray   // => [Lovelace, turing, nil]
names str extract("[A-Z][a-z]+") toArray      // => [Ada, nil, nil]
names str slice(-6) toArray                  // => [velace, turing, nil]
```

Masks from `str` select rows like any other:

```clay
df = DataFrame fromColumns(#{code: ["UK-01", "US-17", "UK-22"], qty: [3, 5, 2]})
(df where(df col("code") str startsWith("UK"))) col("qty") sum   // => 5
(df withColumn("country", df col("code") str slice(0, 2))) col("country") toArray   // => [UK, US, UK]
```

To join strings to other strings, `+` works on a Series of strings as it does on numbers:
`df col("first") + " " + df col("last")`.

## Order and counting

### `sort(desc)`, `argsort(desc)`

`sort` gives the values in order (`sort(true)`: largest first); `argsort` gives the indices that
would put them in order. Both are stable (equal values keep their order) and put `nil` last either
way. Mixed numbers and Strings put the numbers first.

```clay
s = Series new([3, nil, 1, 2, 1])
s sort toArray             // => [1, 1, 2, 3, nil]
s sort(true) toArray       // => [3, 2, 1, 1, nil]
s argsort                  // => [2, 4, 3, 0, 1]
```

### `unique`, `nunique`

The distinct values, `nil` left out, in the order they first appear; `nunique` counts them. `3`
and `3.0` are the same value.

```clay
Series new([3, nil, 1, 3, 1]) unique toArray   // => [3, 1]
```

### `valueCounts`

A DataFrame of each distinct value and how often it appears, most frequent first (ties in order
of first appearance); `nil` isn't counted. The columns are the Series' name (or `"value"`) and
`"count"`.

```clay
Series new(["x", "y", "y", nil, "x", "y"], "letter") valueCounts println
```

```text
   letter  count
0  y           3
1  x           2
```

## Running values

| Method | Gives |
|--------|-------|
| `cumsum` | the running total; a `nil` stays `nil` and is skipped |
| `diff(n)` | each value minus the one `n` places before (default 1); `nil` for the first `n` |
| `shift(n, fill)` | the values moved `n` places later (earlier for a negative `n`); `fill` (default `nil`) takes the gap |

```clay
s = Series new([1, 4, nil, 16])
s cumsum toArray           // => [1, 5, nil, 21]
s diff toArray             // => [nil, 3, nil, nil]
s shift toArray            // => [nil, 1, 4, nil]
s shift(-1, 0) toArray     // => [4, nil, 16, 0]
```

## Summaries

All skip `nil`. Booleans count as 1 and 0, so `(s > 5) sum` counts the matches. A non-number
(other than a boolean) raises, except in `count`, `min`, `max` and `mode`.

| Method | Gives |
|--------|-------|
| `sum` | the total (0 when there are no values) |
| `mean` | the mean, a float (`nil` when there are no values) |
| `median` | `quantile(0.5)` |
| `quantile(q)` | the value below which a fraction `q` (0 to 1) of the values lie, interpolating linearly between the nearest two, as pandas does |
| `var(ddof)` | the variance; `ddof` 1 (the default) divides by `n - 1` (the sample's), 0 by `n` (the population's); `nil` with too few values |
| `std(ddof)` | the square root of `var(ddof)` |
| `min`, `max` | the smallest and largest value; Strings compare byte by byte; `nil` when there are none |
| `mode` | the most frequent value, of any type; on a tie, the one that appears first; `nil` when there are none |

```clay
s = Series new([4, nil, 1, 3, 2])
s sum                      // => 10
s mean                     // => 2.5
s median                   // => 2.5
s quantile(0.25)           // => 1.75
s var                      // => 1.6666666
s std(0)                   // => 1.118034
((s > 1) sum)              // => 3
Series new(["pear", "fig"]) min   // => fig
Series new(["b", "a", "a", "b"]) mode   // => b
```

## Printing

`println` and `toString` show the index and values, then the name, size and dtype. A float column
shows whole numbers with `.0`. Past 10 values, the first and last 5 are shown.

```clay
Series new([1.0, nil, 2.5], "x") println
```

```text
0  1.0
1  nil
2  2.5
name: x, size: 3, dtype: float
```

## Helpers on the prototype

These are sent to `Series` itself and used throughout the brick:

| Method | Gives |
|--------|-------|
| `Series isSeries(v)` | whether `v` is a Series |
| `Series isFloat(n)` | whether the number `n` is a float (`3.0`) rather than an integer (`3`): both print as `3` |
| `Series kindOf(v)` | the dtype a single value would have |
| `Series compare(a, b)` | -1, 0 or 1, in the order `sort` uses; raises for values that can't be compared |
| `Series format(v, dtype)` | the text a table shows for `v` |

```clay
Series isFloat(3.0)            // => true
Series isFloat(3)              // => false
Series compare("b", "a")       // => 1
```
