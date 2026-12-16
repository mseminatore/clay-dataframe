# dataframe

Tables of named, typed columns for [Clay](https://github.com/mseminatore/clay): load them from
CSV or SQLite, then select, filter, sort, group, join, clean and summarize them, like a small
pandas. Needs Clay 0.3.17 or later.

```clay
import("dataframe")

df = DataFrame fromColumns(#{
    name: ["Ada", "Alan", "Grace", "Linus"],
    age: [36, 41, 85, nil],
    team: ["a", "b", "a", "b"]
})

df where(df col("age") > 40) println
df col("age") mean println              // nil (missing) is skipped
df groupBy("team") size println
```

```text
   name   age  team
0  Alan    41  b
1  Grace   85  a
54
   team  size
0  a        2
1  b        2
```

## What it does

- **Series and DataFrame.** A `Series` is one column: values with a name and a dtype (`int`,
  `float`, `string`, `bool`). A `DataFrame` is a table of them. `nil` marks a missing value, and
  every operation returns a new object. [Series](docs/series.md), [DataFrame](docs/dataframe.md)
- **Selecting and filtering.** `col`, `select`, `drop`, `head`, `slice`, and `where` with masks
  built from comparisons: `df where((df col("age") > 40) & (df col("team") eq("a")))`.
  [Rows](docs/dataframe.md#rows)
- **Cleaning.** `replace(0, nil)`, `fillNil` (with a value, the mean, median or mode, forward or
  backward, or `interpolate`, within groups too), `dropNil`, `cast`, `rename`, and `withColumn`
  from a Series, an Array, a value or a block. [Missing values](docs/dataframe.md#missing-values)
- **Strings.** `s str lower`, `trim`, `replace`, `slice`, `contains`, `matches`, `extract`,
  `split` and more, for every value of a column at once. [Strings](docs/series.md#strings)
- **Arithmetic and statistics.** Column arithmetic, `sum`, `mean`, `median`, `quantile`, `std`,
  `describe`, `valueCounts`, `cumsum`, `diff`, `shift`. [Series](docs/series.md#summaries)
- **Sorting, grouping, joining.** Multi-column stable `sort`; `groupBy` with `size`, `mean`, `agg`
  and more; `join` (inner, left, right, outer) and `concat`; `pivot` and `melt` between wide and
  long tables. [Groups](docs/groups.md), [Combining](docs/dataframe.md#combining),
  [Reshaping](docs/dataframe.md#reshaping)
- **Scaling.** `standardize` and `normalize`, with a training split's statistics reusable on a
  test split. [Scaling](docs/dataframe.md#scaling)
- **CSV and SQLite.** `readCsv` with type inference, any separator (`#{sep: ";"}`) and missing-value
  markers; `writeCsv`; `.gz` and `.zip` files with the optional
  [zip brick](https://github.com/mseminatore/clay-zip); `DataFrame query(db, sql)` and `toDb`.
  [CSV](docs/dataframe.md#csv), [Compressed files](docs/dataframe.md#compressed-files),
  [SQLite](docs/dataframe.md#sqlite)
- **Random order.** Seeded `shuffle`, `sample` and `split` for repeatable train/test splits.
  [Random order](docs/dataframe.md#random-order)
- **The ann and plot bricks.** `toAnn` gives a network's inputs and targets; `plot` draws line,
  scatter, bar, histogram and box charts. Neither brick is a dependency.
  [With ann and plot](docs/dataframe.md#with-the-ann-and-plot-bricks)

## Documentation

- [Guide](docs/guide.md): a small analysis, from loading a file to preparing data for a model
- [Series](docs/series.md), [DataFrame](docs/dataframe.md), [Groups and random numbers](docs/groups.md):
  every method, with its options, what it returns and how it treats `nil`
- [Coming from pandas](docs/coming-from-pandas.md): pandas code side by side with Clay, and the
  differences that matter

## Install

```sh
clay bricks add github.com/mseminatore/clay-dataframe dataframe
```

then `import("dataframe")`.

## Develop

```sh
clay tests/test_dataframe.clay     # the brick's tests
clay tests/test_docs.clay          # every example in README.md and docs/ runs and gives what it shows
```

`.github/workflows/test.yml` runs both on Linux, macOS and Windows for every push and pull request.
