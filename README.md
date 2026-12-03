# dataframe

Tables of named, typed columns for Clay: build them from columns or rows, then select, filter,
sort, fill in missing values and summarize — like a small pandas.

```clay
import("dataframe")

df = DataFrame fromColumns(#{
    name: ["Ada", "Alan", "Grace", "Linus"],
    age: [36, 41, 85, nil],
    team: ["a", "b", "a", "b"]
})

df where(df col("age") gt(40)) println
//    name   age  team
// 0  Alan    41  b
// 1  Grace   85  a

df sort(["team", "age"], #{desc: [false, true]}) println
df col("age") mean println          // 54 (nil is skipped)
df valueCounts("team") println
df describe println                 // count, mean, std, min, quartiles, max
```

Two objects: a `Series` is one column (an Array of values with a name and a dtype), and a
`DataFrame` is a table of Series of equal length. Every operation returns a new object and
leaves the receiver as it was. `nil` means a missing value. Rows are numbered `0..rows-1`
(there is no row index), and a row read out is a Dict of column name to value.

## Series

```clay
s = Series new([3, 1, nil, 4], "x")   // from an Array, a Range or another Series
s dtype                                // "int" ("float", "string", "bool", "object", "nil")
```

| Kind | Methods |
|------|---------|
| Access | `name`, `dtype`, `size`, `at(i)` (negative from the end), `first`, `last`, `toArray`, `each { \|v, i\| }`, `take(indices)`, `slice(a, b)`, `head(n)`, `tail(n)`, `rename(name)`, `==` (same values) |
| Arithmetic | `+ - * %` with a Series, an Array or one value; `/` always gives floats (`intDiv` for integer division); `-s`, `abs`, `round(digits)` |
| Comparison | `gt ge lt le eq ne` give a bool Series (nil gives false); `between(lo, hi)`, `isIn(array)` |
| Masks | `(a gt(1)) & (b lt(5))`, `\|`, `!mask` |
| Missing | `isNil`, `notNil`, `fillNil(v)`, `dropNil`, `replace(old, new)` (`replace(0, nil)` marks zeros missing), `count`, `nilCount` |
| Transform | `map { \|v\| }` (nil stays nil), `cast("int" / "float" / "string" / "bool")`, `cumsum`, `diff(n)`, `shift(n, fill)` |
| Order | `sort(desc)`, `argsort(desc)` (stable, nil last), `unique`, `nunique`, `valueCounts` |
| Summary | `sum`, `mean`, `median`, `quantile(q)`, `var(ddof)`, `std(ddof)`, `min`, `max` — nil is skipped, and booleans count as 1 and 0, so `(s gt(5)) sum` counts matches |

Comparisons are methods rather than `>`, `<`, `==`: in the VM, an overloaded comparison operator's
result is turned into `true`/`false`, so `s > 2` can't give a Series. (`==` on two Series compares
them whole.)

## DataFrame

| Kind | Methods |
|------|---------|
| Build | `DataFrame fromColumns(#{a: [...], b: series})`, `fromRows(arrayOfDicts, names)` (takes `Db query` and `Csv parseWithHeader` results), `fromArrays(rows, names)`, `fromSeries(list)`, `new` (empty) |
| Shape | `rows`, `cols`, `shape`, `isEmpty`, `names`, `types`, `has(name)`, `info` |
| Columns | `col(name)`, `select(names)`, `drop(names)`, `rename(#{old: "new"})`, `withColumn(name, seriesOrArrayOrBlockOrValue)`, `cast(#{col: "float"})` |
| Rows | `row(i)`, `each { \|row, i\| }`, `take(indices)`, `slice(a, b)`, `head(n)`, `tail(n)`, `where(mask)`, `filter { \|row\| }` |
| Missing | `replace(old, new, #{cols: [...]})`, `fillNil(valueOrDict)`, `dropNil(#{cols: [...]})` |
| Order | `sort(nameOrNames, #{desc: boolOrArray})` (stable, nil last) |
| Combine | `concat(other)` (columns matched by name) |
| Summary | `sum`, `mean`, `median`, `std`, `var`, `min`, `max` (Dicts over the numeric columns), `count`, `describe`, `valueCounts(name)` |
| Convert | `toRows`, `toColumns`, `toString(maxRows)`, `==` |

`withColumn` with a block calls it with each row as a Dict:

```clay
df = df withColumn("senior", { |r| (r get("age") ?? 0) > 60 })
```

## Coming next

`groupBy` / `agg`, `join`, CSV and `Db` loading and saving, `shuffle` / `split` / `sample`, and
hand-offs to the `plot` and `ann` bricks.

## Develop

```sh
clay tests/test_dataframe.clay       # a brick can import itself by name
```

`.github/workflows/test.yml` runs the tests on Linux, macOS and Windows for every push and
pull request on GitHub.
