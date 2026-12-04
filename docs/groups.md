# Groups and random numbers

[← Back to the README](../README.md) · [Series](series.md) · [DataFrame](dataframe.md) · [Guide](guide.md) · [Coming from pandas](coming-from-pandas.md)

Examples on these pages leave out `import("dataframe")`. A line ending in `// => value` shows
what the expression gives, as `println` would print it. They use this frame:

```clay norun
staff = DataFrame fromColumns(#{
    name: ["Ada", "Alan", "Grace", "Linus", "Barbara", "Ken"],
    age: [36, 41, 85, nil, 41, 70],
    team: ["b", "a", "b", "a", nil, "b"]
})
```

- [DataFrameGroups](#dataframegroups)
  - [Summaries](#summaries)
  - [agg](#aggspec)
  - [The groups themselves](#the-groups-themselves)
- [DataFrameRandom](#dataframerandom)

## DataFrameGroups

`df groupBy("team")`, or `groupBy(["team", "year"])` for several key columns, splits the rows by
their key values and gives a `DataFrameGroups`. Rows with equal keys form a group (`3` and `3.0`
are equal). A `nil` key is a group of its own.

The summaries below return a DataFrame with the key columns first and one row per group. Groups
are sorted by their keys, `nil` last; `groupBy(keys, #{sort: false})` keeps them in the order
they first appear instead.

```clay
staff = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara", "Ken"], age: [36, 41, 85, nil, 41, 70], team: ["b", "a", "b", "a", nil, "b"]})
g = staff groupBy("team")
g ngroups                                          // => 3
g size println
```

```text
   team  size
0  a        2
1  b        3
2  nil      1
```

### Summaries

| Method | Gives, per group |
|--------|------------------|
| `size` | the number of rows (a column named `size`) |
| `count` | the number of values that aren't `nil`, for every column but the keys |
| `sum`, `mean`, `median`, `min`, `max`, `std`, `var` | that [summary](series.md#summaries) of every numeric column but the keys |
| `first`, `last` | the first or last value of every column but the keys, `nil` included |
| `nunique` | the number of distinct values of every column but the keys |

```clay
staff = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara", "Ken"], age: [36, 41, 85, nil, 41, 70], team: ["b", "a", "b", "a", nil, "b"]})
g = staff groupBy("team")
g sum col("age") toArray                           // => [41, 191, 41]
g count col("age") toArray                         // => [1, 3, 1]
g first col("name") toArray                        // => [Alan, Ada, Barbara]
(staff groupBy("team", #{sort: false})) size col("team") toArray   // => [b, a, nil]
```

### `agg(spec)`

Several summaries at once. `spec` is a Dict of column to what to compute:

| Value | Gives |
|-------|-------|
| a name: `"mean"` | one column, named like the source column |
| an Array of names: `["min", "max"]` | one column per name, named `age_min`, `age_max`, ... |
| a block: `{ \|series\| ... }` | one column of the block's result, given each group's values of that column as a Series |

The names are those of the summaries above: `size`, `count`, `sum`, `mean`, `median`, `min`,
`max`, `std`, `var`, `first`, `last`, `nunique`. `"size"` counts rows, so any column will do for
it. An unknown name, an unknown column or two results with one name raise.

```clay
staff = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara", "Ken"], age: [36, 41, 85, nil, 41, 70], team: ["b", "a", "b", "a", nil, "b"]})
staff groupBy("team") agg(#{age: ["min", "max"], name: { |s| s toArray join("/") }}) println
```

```text
   team  age_min  age_max  name
0  a          41       41  Alan/Linus
1  b          36       85  Ada/Grace/Ken
2  nil        41       41  Barbara
```

### The groups themselves

| Method | Gives |
|--------|-------|
| `keys` | a DataFrame of the key columns, one row per group |
| `keyNames` | the key column names |
| `ngroups` | the number of groups |
| `get(key)` | the rows of one group as a DataFrame: `get("a")`, or `get(["a", 2020])` for two keys; `get(nil)` for the `nil` group. An unknown group raises |
| `each { \|key, rows\| ... }` | runs the block for each group, in order: `key` a Dict of the key values, `rows` the group's DataFrame |

```clay
staff = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara", "Ken"], age: [36, 41, 85, nil, 41, 70], team: ["b", "a", "b", "a", nil, "b"]})
g = staff groupBy("team")
(g get("a")) col("name") toArray                  // => [Alan, Linus]
g each { |key, rows| (key get("team") toString + ": " + rows rows toString) println }
```

```text
a: 2
b: 3
nil: 1
```

## DataFrameRandom

The small seeded generator behind `shuffle`, `sample` and `split`, so that a seed repeats the same
results (Clay's `Math random` can't be seeded). It is the Park-Miller "minimal standard"
generator: fine for shuffling and sampling, not for anything secret.

| Method | Gives |
|--------|-------|
| `DataFrameRandom new(seed)` | a generator; any integer seed, or none for one taken from `Math random` |
| `next` | the next integer, from 1 to 2^31 - 2 |
| `float` | a float from 0 up to, not including, 1 |
| `below(n)` | an integer from 0 to `n - 1` |
| `shuffled(array)` | a new Array of the items in random order |

```clay
r = DataFrameRandom new(42)
again = DataFrameRandom new(42)
r next == again next                     // => true
r below(6) < 6                           // => true
(r shuffled([1, 2, 3, 4])) sort          // => [1, 2, 3, 4]
```
