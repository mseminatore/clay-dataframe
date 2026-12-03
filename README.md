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

df where(df col("age") > 40) println
//    name   age  team
// 0  Alan    41  b
// 1  Grace   85  a

df sort(["team", "age"], #{desc: [false, true]}) println
df col("age") mean println          // 54 (nil is skipped)
df valueCounts("team") println
df describe println                 // count, mean, std, min, quartiles, max
```

A `Series` is one column (an Array of values with a name and a dtype), a `DataFrame` is a table
of Series of equal length, and `groupBy` gives a `DataFrameGroups`. Every operation returns a new
object and leaves the receiver as it was. `nil` means a missing value. Rows are numbered `0..rows-1`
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
| Comparison | `>`, `>=`, `<`, `<=` (or `gt ge lt le`), `eq`, `ne` give a bool Series (nil gives false); `between(lo, hi)`, `isIn(array)` |
| Masks | `(a > 1) & (b < 5)`, `\|`, `!mask` (parenthesize: `&` binds tighter than `<`) |
| Missing | `isNil`, `notNil`, `fillNil(v)`, `dropNil`, `replace(old, new)` (`replace(0, nil)` marks zeros missing), `count`, `nilCount` |
| Transform | `map { \|v\| }` (nil stays nil), `cast("int" / "float" / "string" / "bool")`, `cumsum`, `diff(n)`, `shift(n, fill)` |
| Order | `sort(desc)`, `argsort(desc)` (stable, nil last), `unique`, `nunique`, `valueCounts` |
| Summary | `sum`, `mean`, `median`, `quantile(q)`, `var(ddof)`, `std(ddof)`, `min`, `max` — nil is skipped, and booleans count as 1 and 0, so `(s > 5) sum` counts matches |

Equality is `eq` / `ne`, because `==` on two Series compares them whole, as conditions and tests
need. The comparison operators need Clay 0.3.16 or later.

## DataFrame

| Kind | Methods |
|------|---------|
| Build | `DataFrame fromColumns(#{a: [...], b: series})`, `fromRows(arrayOfDicts, names)` (takes `Db query` and `Csv parseWithHeader` results), `fromArrays(rows, names)`, `fromSeries(list)`, `new` (empty) |
| Shape | `rows`, `cols`, `shape`, `isEmpty`, `names`, `types`, `has(name)`, `info` |
| Columns | `col(name)`, `select(names)`, `drop(names)`, `rename(#{old: "new"})`, `withColumn(name, seriesOrArrayOrBlockOrValue)`, `cast(#{col: "float"})` |
| Rows | `row(i)`, `each { \|row, i\| }`, `take(indices)`, `slice(a, b)`, `head(n)`, `tail(n)`, `where(mask)`, `filter { \|row\| }` |
| Missing | `replace(old, new, #{cols: [...]})`, `fillNil(valueOrDict)`, `dropNil(#{cols: [...]})` |
| Order | `sort(nameOrNames, #{desc: boolOrArray})` (stable, nil last) |
| Scale | `standardize(opts)` (mean 0, std 1), `normalize(opts)` (0 to 1): see [Scaling](#scaling) |
| Combine | `concat(other)` (columns matched by name) |
| Summary | `sum`, `mean`, `median`, `std`, `var`, `min`, `max` (Dicts over the numeric columns), `count`, `describe`, `valueCounts(name)` |
| Convert | `toRows`, `toColumns`, `toString(maxRows)`, `==` |

`withColumn` with a block calls it with each row as a Dict:

```clay
df = df withColumn("senior", { |r| (r get("age") ?? 0) > 60 })
```

## Scaling

```clay
z = df standardize(#{except: ["quality"]})   // each column: (x - mean) / std
n = df normalize(#{except: ["quality"]})     // each column: (x - min) / (max - min)
```

Both scale every numeric column unless `cols: [...]` picks them, and `except: [...]` leaves some
out (a label, say). The results are floats; `nil` stays `nil`; a constant column (std or range 0)
becomes 0s. `standardize` uses the population standard deviation, as ann and scikit-learn do
(`ddof: 1` for the sample's).

To scale a validation or test split the way the training split was, compute the statistics on the
training split and pass them in. Only the columns they name are scaled:

```clay
feats = (train names) filter { |c| c != "quality" }

// standardize both with the training split's mean and std
mu = train select(feats) mean
sd = train select(feats) std(0)
zTrain = train standardize(#{mean: mu, std: sd})
zTest = test standardize(#{mean: mu, std: sd})

// or normalize both with the training split's range
lo = train select(feats) min
hi = train select(feats) max
nTrain = train normalize(#{min: lo, max: hi})
nTest = test normalize(#{min: lo, max: hi})   // test values may fall outside 0..1
```

## Grouping

`df groupBy("team")` (or an Array of key columns) gives a `DataFrameGroups`. Its summaries return
a DataFrame with the key columns and one row per group, sorted by key with nil last
(`groupBy(keys, #{sort: false})` keeps the order in which groups first appear). A nil key is a
group of its own.

```clay
g = df groupBy("team")
g size                      // team, size: rows per group
g mean                      // team and the mean of each numeric column
g agg(#{age: ["min", "max"], name: { |s| s toArray join("/") }})
//    team  age_min  age_max  name
// 0  a          36       85  Ada/Grace
// 1  b          41       41  Alan/Linus
g get("a")                  // the rows of one group (get(["a", 2020]) for two keys)
g each { |key, rows| ... }  // key is a Dict of the key values
```

| Method | Gives |
|--------|-------|
| `size` | rows per group |
| `count` | non-nil values per column |
| `sum`, `mean`, `median`, `min`, `max`, `std`, `var` | over the numeric columns |
| `first`, `last`, `nunique` | over every column |
| `agg(#{col: how})` | `how` is one of those names, an Array of them (columns `col_min`, `col_max`, ...), or a block given the group's Series |
| `keys`, `keyNames`, `ngroups`, `get(key)`, `each { \|keyDict, frame\| }` | the groups themselves |

## Joining

```clay
orders join(customers, #{on: "customerId", how: "left"})
posts join(users, #{leftOn: "userId", rightOn: "id"})
sales join(targets, #{on: ["region", "year"], suffixes: ["", "_target"]})
```

`how` is `"inner"` (the default), `"left"`, `"right"` or `"outer"`. Rows come in the left frame's
order, each with its matches in the right frame's order (`"right"` follows the right frame;
`"outer"` adds the unmatched right rows at the end). With `on`, the key columns appear once;
other columns both frames have get the suffixes, `["_x", "_y"]` by default. A nil key matches
nothing, as in SQL, and `3` matches `3.0`.

## CSV

```clay
df = DataFrame readCsv("data.csv")
df = DataFrame parseCsv(text, #{sep: ";", nil: ["", "-"], types: #{zip: "string"}})
df writeCsv("out.csv")
text = df toCsv(#{header: false})
```

Reading uses `stdlib/csv` (quoted fields, `""` inside quotes, `\n` or `\r\n`; blank lines are
skipped). Each column's type is inferred: int when every value is an integer, float when every
value is a number, bool when every value is `true` or `false` (any case), text otherwise. The
options:

| Option | Meaning |
|--------|---------|
| `header` | `false`: the first line is data (columns are then `c0`, `c1`, ... unless `names` is given) |
| `names` | the column names (replacing the header line's) |
| `sep` | the separator, one character (default `,`) |
| `nil` | the texts that mean missing (default `""`, `NA`, `N/A`, `NaN`, `nan`, `null`, `NULL`) |
| `types` | `#{col: "string"}`: a column's type instead of inferring it (`int`, `float`, `string`, `bool`) |
| `infer` | `false`: keep every column as text |

Writing puts `nil` as an empty field and keeps a whole float's `.0`, so the file reads back as the
same frame.

## SQLite

```clay
db = Db open("app.db")
df toDb(db, "people")                              // a new table from the dtypes
df toDb(db, "people", #{ifExists: "append"})       // or "replace"; the default "fail" raises
adults = DataFrame query(db, "SELECT * FROM people WHERE age >= 18")
```

`toDb` writes in one transaction, rolled back if SQLite rejects a row. New tables get `INTEGER`,
`REAL` or `TEXT` columns; booleans are stored as 1 and 0 and come back as integers.

## Random order

```clay
df shuffle(#{seed: 42})            // every row, in random order
df sample(100, #{seed: 1})         // 100 rows (#{replace: true} allows repeats)
[train, test] = (df shuffle(#{seed: 42})) split(0.8)
```

Without a seed the order differs each run. `split` keeps the rows in order, so shuffle first for a
random split. The generator, `DataFrameRandom new(seed)` (`next`, `float`, `below(n)`,
`shuffled(array)`), can be used on its own.

## With the ann and plot bricks

Neither is a dependency: `toMatrix` and `toAnn` give plain Arrays, which `ann` takes anywhere it
takes data, and `plot` draws with the `Plot` of a program that imports the plot brick.

```clay norun
import("dataframe")
import("ann")
import("plot")

names = ["Pregnancies", "Glucose", "BloodPressure", "SkinThickness", "Insulin",
         "BMI", "DiabetesPedigreeFunction", "Age", "Outcome"]
df = DataFrame readCsv("pima-indians-diabetes.csv", #{header: false, names: names})
df = df replace(0, nil, #{cols: ["Glucose", "BloodPressure", "SkinThickness", "Insulin", "BMI"]})
[train, test] = (df shuffle(#{seed: 1})) split(0.8)
means = train mean
[x, y] = (train fillNil(means)) toAnn(#{label: "Outcome"})        // inputs, targets
[xt, yt] = (test fillNil(means)) toAnn(#{label: "Outcome"})

df plot("hist", #{y: "Glucose", bins: 30})
Plot savefig("glucose.png")
[fig, axs] = Plot subplots(1, 2)
(df groupBy("Outcome") mean) plot("bar", #{x: "Outcome", y: "Glucose", ax: axs at(0)})
df plot("scatter", #{x: "Glucose", y: "BMI", c: df col("Outcome") toArray, ax: axs at(1)})
```

| Method | Gives |
|--------|-------|
| `toMatrix(names)` | the rows as Arrays of numbers (booleans as 1 and 0); a nil or a non-number raises, naming the column |
| `toAnn(#{label, features, oneHot})` | `[inputs, targets]`: every column but `label` as inputs (or `features`), targets as one-number rows or, with `oneHot: k`, rows of `k` |
| `plot(kind, opts)` | a `"line"`, `"scatter"`, `"bar"`, `"hist"` or `"box"` chart: `x` and `y` name columns (`y` may be an Array), `bins` for hist, `ax` an Axes from `Plot subplots`; other options go to the plot call. Axis labels come from the column names, and several columns get a legend |

Redoing a Pima diabetes classifier this way (load, mark zeros missing, split, impute and
standardize with the training split's statistics, train) gives exactly the accuracies of the
hand-written original, with about 30 lines of data handling in place of about 100.

## Develop

```sh
clay tests/test_dataframe.clay       # a brick can import itself by name
```

`.github/workflows/test.yml` runs the tests on Linux, macOS and Windows for every push and
pull request on GitHub.
