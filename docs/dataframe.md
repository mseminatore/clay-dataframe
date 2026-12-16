# DataFrame

[← Back to the README](../README.md) · [Series](series.md) · [Groups and random numbers](groups.md) · [Guide](guide.md) · [Coming from pandas](coming-from-pandas.md)

A `DataFrame` is a table: named [Series](series.md) columns of equal length, in order. Rows are
numbered `0..rows-1` (there is no row index), and a row read out is a Dict of column name to
value. `nil` marks a missing value.

Every method returns a new DataFrame (or a value) and leaves the receiver as it was. Columns that
an operation doesn't touch are shared between the old frame and the new one, which is safe
because nothing changes them.

Examples on these pages leave out `import("dataframe")`. A line ending in `// => value` shows
what the expression gives, as `println` would print it. Most examples use this frame:

```clay norun
people = DataFrame fromColumns(#{
    name: ["Ada", "Alan", "Grace", "Linus", "Barbara"],
    age: [36, 41, 85, nil, 41],
    team: ["a", "b", "a", "b", "a"]
})
```

- [Making a frame](#making-a-frame)
- [Shape and columns](#shape-and-columns)
- [Rows](#rows)
- [Changing columns](#changing-columns)
- [Missing values](#missing-values)
- [Sorting](#sorting)
- [Combining](#combining)
- [Reshaping](#reshaping)
- [Summaries](#summaries)
- [Scaling](#scaling)
- [Random order](#random-order)
- [CSV](#csv)
- [SQLite](#sqlite)
- [With the ann and plot bricks](#with-the-ann-and-plot-bricks)
- [Converting and printing](#converting-and-printing)

## Making a frame

### `DataFrame fromColumns(columns)`

A Dict of column name to an Array, Range or Series; the columns come in the Dict's order. Every
column must have the same length, or it raises. Each column's dtype is worked out from its values.

```clay
df = DataFrame fromColumns(#{n: 1..3, s: ["a", "b", "c"]})
df shape                       // => [3, 2]
df types                       // => {n: int, s: string}
```

### `DataFrame fromRows(rows, names)`

An Array of Dicts, one per row: what `Db query` and `Csv parseWithHeader` give. The columns are
`names`, or every key in the order keys first appear. A row without a key gets `nil` there.

```clay
df = DataFrame fromRows([#{a: 1, b: "x"}, #{a: 2, c: true}])
df names                       // => [a, b, c]
df col("c") toArray            // => [nil, true]
```

### `DataFrame fromArrays(rows, names)`

An Array of Arrays, one per row, and the column names. A row of the wrong length raises.

```clay
df = DataFrame fromArrays([[1, "x"], [2, "y"]], ["n", "s"])
df row(1)                      // => {n: 2, s: y}
```

### `DataFrame fromSeries(list)`

An Array of Series, each with a name; the names become the columns. A missing or repeated name
raises.

### `DataFrame new`

An empty frame: no rows, no columns.

Files and databases: [`readCsv`, `parseCsv`](#csv) and [`query`](#sqlite).

## Shape and columns

| Method | Gives |
|--------|-------|
| `rows`, `cols` | the number of rows and of columns |
| `shape` | `[rows, cols]` |
| `isEmpty` | `true` when there are no rows |
| `names` | the column names, in order |
| `types` | a Dict of column name to dtype |
| `has(name)` | whether there is such a column |
| `col(name)` | the column, a Series; an unknown name raises, listing the columns |
| `info` | a text summary: the size, then each column's dtype and number of `nil`s |

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
people shape                   // => [5, 3]
people col("age") at(1)        // => 41
people has("height")           // => false
people info println
```

```text
5 rows, 3 columns
  name  string  0 nil
  age   int     1 nil
  team  string  0 nil
```

### `select(names)`, `drop(names)`

The frame with only those columns, in the order given, or without them. A single name works as
well as an Array. An unknown name raises.

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
people select(["team", "name"]) names     // => [team, name]
people drop("age") names                  // => [name, team]
```

## Rows

### `row(i)`

Row `i` as a Dict; negative counts from the end. Out of range raises.

### `each { |row, index| ... }`

Runs the block for each row (a Dict); returns the frame.

### `take(indices)`, `slice(start, stop)`, `head(n)`, `tail(n)`

The rows at those indices, in that order; the rows from `start` up to, not including, `stop`
(default: the end; bounds are clamped); the first or last `n` rows (default 5).

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
people row(-1) get("name")                 // => Barbara
people take([2, 0]) col("name") toArray    // => [Grace, Ada]
people head(2) col("name") toArray         // => [Ada, Alan]
```

### `where(mask)`

The rows where `mask` is `true`. A mask is a `"bool"` Series (a comparison of a column) or an
Array of booleans, one per row; `nil` counts as `false`. Anything else raises, as does a mask of
the wrong length.

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
(people where(people col("age") > 40)) col("name") toArray     // => [Alan, Grace, Barbara]
a = people col("age")
t = people col("team")
(people where((t eq("a")) & (a < 50))) col("name") toArray    // => [Ada, Barbara]
```

### `filter { |row| ... }`

The rows for which the block, given each row as a Dict, returns `true`. Slower than `where`
(it makes a Dict per row) but takes any test.

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
(people filter { |r| (r get("name")) startsWith("A") }) rows    // => 2
```

## Changing columns

### `withColumn(name, value)`

The frame with a new column, or with that column replaced (it keeps its place). `value` is:

- a Series or Array, one value per row (a different length raises);
- a block, called with each row as a Dict;
- any other value, used for every row.

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
df = people withColumn("age", people col("age") fillNil(0))
df col("age") at(3)                        // => 0
df = people withColumn("label", { |r| r get("name") + "/" + r get("team") })
df col("label") at(0)                      // => Ada/a
(people withColumn("one", 1)) names        // => [name, age, team, one]
```

### `rename(mapping)`

`#{old: "new", ...}`. An unknown column raises, as does a rename that would give two columns one
name.

### `cast(mapping)`

`#{col: "float", ...}`: those columns converted with [Series `cast`](series.md#casttype).

## Missing values

### `replace(old, new, opts)`

Every value equal to `old` replaced with `new`, in every column or in `#{cols: [...]}`.
`replace(0, nil, ...)` marks zeros as missing.

### `fillNil(value)`

Every `nil` replaced: with one value, or per column with a Dict of column to value (the other
columns are left alone). A Dict from [`mean`](#summaries) fills each gap with its column's mean.

`fillNil` also takes a rule, a Dict with a `strategy` or a `method`:

| Option | Meaning |
|--------|---------|
| `strategy` | `"mean"`, `"median"` or `"mode"`: each column's gaps get that statistic of its own values |
| `method` | `"forward"`: each gap takes the last value above it; `"backward"`: the next value below; `"linear"`: the point on a straight line between the values above and below, by row position |
| `limit` | with a method: at most this many `nil`s in a row are filled, the rest of a longer run stay `nil` |
| `cols` | the columns to fill. Default: the numeric columns for `mean`, `median` and `linear`, every column otherwise |
| `by` | a key column, or several: each group of rows with the same keys is filled from its own values only. The key columns themselves aren't filled |

`mean`, `median` and `linear` on a column that isn't numeric raise. A gap with nothing to fill it
from (a group with no values, a `nil` at the top for `forward`, or one not between two values for
`linear`) stays `nil`. A column named `strategy`
or `method` can't be filled by name with a Dict; use [`withColumn`](#withcolumnname-value) and
the Series's `fillNil`.

### `interpolate(opts)`

`fillNil(#{method: "linear"})`, with any of the options `limit`, `cols` and `by`. pandas also
fills the `nil`s after the last value; here they stay `nil`, as do those before the first.

```clay
temps = DataFrame fromColumns(#{hour: [0, 1, 2, 3, 4, 5], temp: [10, nil, nil, 16, nil, nil]})
temps interpolate col("temp") toArray                      // => [10, 12, 14, 16, nil, nil]
(temps interpolate(#{limit: 1})) col("temp") toArray       // => [10, 12, nil, 16, nil, nil]
(temps fillNil(#{method: "forward", limit: 1})) col("temp") toArray   // => [10, 10, nil, 16, 16, nil]
```

### `dropNil(opts)`

The rows without a `nil` in any column, or in any of `#{cols: [...]}`.

```clay
df = DataFrame fromColumns(#{a: [0, 1, nil], b: [nil, 2, 3]})
(df replace(0, nil, #{cols: ["a"]})) col("a") toArray   // => [nil, 1, nil]
(df fillNil(#{a: -1})) col("a") toArray                 // => [0, 1, -1]
df dropNil rows                                          // => 1
(df dropNil(#{cols: ["a"]})) rows                        // => 2
(df fillNil(df mean)) col("b") toArray                   // => [2.5, 2, 3]
```

```clay
sales = DataFrame fromColumns(#{
    store: ["a", "a", "b", "b", "b"],
    price: [10, nil, 20, nil, 24],
    open: ["yes", nil, "no", "no", nil]
})
(sales fillNil(#{strategy: "median"})) col("price") toArray          // => [10, 20, 20, 20, 24]
(sales fillNil(#{strategy: "mean", by: "store"})) col("price") toArray  // => [10, 10, 20, 22, 24]
(sales fillNil(#{strategy: "mode"})) col("open") toArray             // => [yes, no, no, no, no]
(sales fillNil(#{method: "forward", by: "store"})) col("open") toArray   // => [yes, yes, no, no, no]
```

## Sorting

### `sort(by, opts)`

The rows ordered by one column (`"age"`) or several (`["team", "age"]`: by team, then by age within
a team). `#{desc: true}` sorts largest first; `#{desc: [false, true]}` sets it per column. The sort
is stable (rows that tie keep their order), and `nil` goes last either way.

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
(people sort("age")) col("name") toArray      // => [Ada, Alan, Barbara, Grace, Linus]
(people sort(["team", "age"], #{desc: [false, true]})) col("name") toArray   // => [Grace, Barbara, Ada, Alan, Linus]
```

## Combining

### `concat(other)`

The rows of both frames, this frame's first. Columns are matched by name; a column only one frame
has is `nil` in the other's rows. The columns come in this frame's order, then the other's new
ones.

```clay
a = DataFrame fromColumns(#{x: [1], y: ["a"]})
b = DataFrame fromColumns(#{y: ["b"], z: [true]})
(a concat(b)) toColumns                    // => {x: [1, nil], y: [a, b], z: [nil, true]}
```

### `join(other, opts)`

The rows of both frames matched on key columns, like SQL's join. opts:

| Option | Meaning |
|--------|---------|
| `on` | the key column (or an Array of them) both frames have |
| `leftOn`, `rightOn` | instead of `on`, the keys in this frame and in `other` when their names differ |
| `how` | `"inner"` (default): only rows that match; `"left"`: every row of this frame; `"right"`: every row of `other`; `"outer"`: every row of both |
| `suffixes` | added to the names of other columns both frames have (default `["_x", "_y"]`) |

- A row with several matches appears once per match.
- A `nil` key matches nothing, as in SQL; `3` matches `3.0`.
- Rows come in this frame's order, each with its matches in `other`'s order. `"right"` follows
  `other`'s order; `"outer"` adds `other`'s unmatched rows at the end.
- With `on`, each key column appears once, taking its value from whichever side the row has. With
  `leftOn`/`rightOn`, both key columns are kept.
- Columns: this frame's, then `other`'s. A missing side gives `nil`.

```clay
staff = DataFrame fromColumns(#{name: ["Ada", "Alan", "Linus"], team: ["b", "a", "c"]})
teams = DataFrame fromColumns(#{team: ["a", "b"], lead: ["Alan", "Grace"]})
(staff join(teams, #{on: "team"})) col("lead") toArray                 // => [Grace, Alan]
(staff join(teams, #{on: "team", how: "left"})) col("lead") toArray    // => [Grace, Alan, nil]
```

### `groupBy(by, opts)`

Splits the rows by the values of key columns: see [Groups](groups.md).

## Reshaping

A *wide* table has one column per measurement (`q1`, `q2`, ...); a *long* one has a row per
measurement, with a column naming it. `melt` turns wide into long, `pivot` long into wide, and
each undoes the other.

### `melt(opts)`

| Option | Meaning |
|--------|---------|
| `id` | a column, or several, to keep on every row |
| `cols` | the columns to melt. Default: every column but the `id` columns |
| `varName` | the name of the column that says which column a value came from. Default `"variable"` |
| `valueName` | the name of the column of values. Default `"value"` |

Each row becomes one row per melted column. The rows come column by column, as in pandas: every
row's first melted column, then every row's second, and so on.

```clay
wide = DataFrame fromColumns(#{name: ["Ada", "Alan"], q1: [10, 20], q2: [11, nil]})
long = wide melt(#{id: "name", varName: "quarter", valueName: "sales"})
long println
```

```text
   name  quarter  sales
0  Ada   q1          10
1  Alan  q1          20
2  Ada   q2          11
3  Alan  q2         nil
```

### `pivot(opts)`

| Option | Meaning |
|--------|---------|
| `index` | a column, or several: one row for each different value (or combination) |
| `columns` | one column: one new column for each different value, named by the value as text |
| `values` | the column whose values fill the table. May be left out when exactly one other column is left |
| `agg` | how to combine several rows that land in the same cell: any name [`groupBy agg`](groups.md#aggspec) knows (`"sum"`, `"mean"`, `"count"`, ...) or a block given a Series of them |

The rows come sorted by `index`, the new columns sorted by value. A cell no row fills is `nil`.
Rows with `nil` in an `index` or `columns` column are left out. Without `agg`, two rows for the
same cell raise an error naming it.

```clay continue
long pivot(#{index: "name", columns: "quarter", values: "sales"}) println
```

```text
   name  q1   q2
0  Ada   10   11
1  Alan  20  nil
```

With repeated pairs, `agg` makes it a summary table, like pandas' `pivot_table`:

```clay
sales = DataFrame fromColumns(#{
    store: ["north", "north", "south", "north", "south"],
    month: ["jan", "jan", "jan", "feb", "feb"],
    amount: [5, 7, 3, 4, 6]
})
sales pivot(#{index: "store", columns: "month", values: "amount", agg: "sum"}) println
```

```text
   store  feb  jan
0  north    4   12
1  south    6    3
```

## Summaries

| Method | Gives |
|--------|-------|
| `sum`, `mean`, `median`, `min`, `max` | a Dict of column to value, over the numeric columns ([Series summaries](series.md#summaries)) |
| `std(ddof)`, `var(ddof)` | the same; `ddof` 1 (default) for the sample's, 0 for the population's |
| `count` | a Dict of column to the number of values that aren't `nil`, over every column |
| `mode` | a Dict of column to its most frequent value, over every column |
| `valueCounts(name)` | that column's [`valueCounts`](series.md#valuecounts) |
| `describe` | a DataFrame: a `stat` column (`count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max`) and one column per numeric column |

```clay
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace", "Linus", "Barbara"], age: [36, 41, 85, nil, 41], team: ["a", "b", "a", "b", "a"]})
people sum                     // => {age: 203}
people count                   // => {name: 5, age: 4, team: 5}
people describe println
```

```text
   stat         age
0  count        4.0
1  mean       50.75
2  std    22.954666
3  min         36.0
4  25%        39.75
5  50%         41.0
6  75%         52.0
7  max         85.0
```

The `describe` columns hold floats, so whole numbers there show with `.0`.

## Scaling

### `standardize(opts)`

Each column to mean 0 and standard deviation 1: `(x - mean) / std`.

### `normalize(opts)`

Each column to the range 0 to 1: `(x - min) / (max - min)`.

Both scale every numeric column unless told otherwise. opts:

| Option | Meaning |
|--------|---------|
| `cols` | the columns to scale |
| `except` | columns to leave out (a label, say) |
| `mean`, `std` | for `standardize`: Dicts of column to value to use instead of this frame's (pass the training split's to scale a test split the same way) |
| `min`, `max` | for `normalize`: the same |
| `ddof` | for `standardize`: 1 for the sample std (default 0, the population's, as ann and scikit-learn use) |

- Without `cols`, statistics passed in decide the columns: only the ones they name are scaled.
- A column with a std or range of 0 becomes all 0s; `nil` stays `nil`; the results are floats.
- A non-numeric column in `cols`, or statistics missing a column, raises.

```clay
df = DataFrame fromColumns(#{x: [1, 2, 3, 4], label: ["a", "b", "a", "b"]})
(df standardize) col("x") toArray          // => [-1.3416407, -0.4472136, 0.4472136, 1.3416407]
(df normalize) col("x") toArray            // => [0, 0.33333334, 0.6666667, 1]

train = DataFrame fromColumns(#{x: [0, 10]})
test = DataFrame fromColumns(#{x: [5, 20]})
(test standardize(#{mean: train mean, std: train std(0)})) col("x") toArray   // => [0, 3]
```

## Random order

### `shuffle(opts)`

The rows in random order. `#{seed: 42}` gives the same order every time; without a seed it
differs each run.

### `sample(n, opts)`

`n` rows picked at random, in random order. `#{seed: ...}` as for `shuffle`; `#{replace: true}`
allows a row to be picked more than once (and `n` to exceed the rows). Asking for more rows than
there are, without `replace`, raises.

### `split(fraction)`

`[first, rest]`: the first `fraction` (0 to 1) of the rows, rounded, and the rest, in order.
Shuffle first for a random split.

```clay
df = DataFrame fromColumns(#{n: 1..10})
[train, test] = (df shuffle(#{seed: 42})) split(0.8)
[train rows, test rows]                            // => [8, 2]
(df sample(3, #{seed: 1})) rows                    // => 3
(df shuffle(#{seed: 7})) == (df shuffle(#{seed: 7}))   // => true
```

The generator behind these is [`DataFrameRandom`](groups.md#dataframerandom).

## CSV

### `DataFrame readCsv(path, opts)`, `DataFrame parseCsv(text, opts)`

A file, or CSV text, as a frame. A file may be gzip-compressed or a zip archive: see
[Compressed files](#compressed-files). Reading uses `stdlib/csv`: quoted fields may hold the separator,
`""` for a quote and line breaks; lines end with `\n`, `\r\n` or `\r`; blank lines are skipped. A
missing file raises.

Each column's type is worked out from its text: `int` when every value is an integer, `float`
when every value is a number (`inf` too), `bool` when every value is `true` or `false` (any case),
text otherwise. An integer too long for 62 bits makes its column `float`. A line with fewer fields
than the header gives `nil` for the rest.

| Option | Meaning |
|--------|---------|
| `header` | `false`: the first line is data. The columns are then `c0`, `c1`, ... unless `names` is given |
| `names` | the column names (with a header line, they replace its names). Repeated names raise |
| `sep` | the separator, one character (default `,`): `";"` for semicolon files, `"\t"` for tab-separated |
| `nil` | the texts that mean missing (default `""`, `NA`, `N/A`, `NaN`, `nan`, `null`, `NULL`) |
| `types` | `#{col: "string"}`: a column's type instead of working it out (`int`, `float`, `string`, `bool`), such as ZIP codes that must keep their leading zeros |
| `infer` | `false`: keep every column as text |
| `compression` | `"gzip"`, `"zip"` or `"none"` (`readCsv` only). By default it is worked out from the file's first bytes, so the name doesn't matter |
| `member` | which file to read from a zip archive holding more than one (`readCsv` only) |

```clay
text = "zip;city;pop\n02134;Boston;NA\n10001;New York;8336817\n"
df = DataFrame parseCsv(text, #{sep: ";", types: #{zip: "string"}})
df types                       // => {zip: string, city: string, pop: int}
df col("zip") at(0)            // => 02134
df col("pop") toArray          // => [nil, 8336817]
```

### `toCsv(opts)`, `writeCsv(path, opts)`

The frame as CSV text (ending with a line break), or written to a file (returns the frame). A
field holding the separator, a quote or a line break is quoted; `nil` is an empty field; a whole
float keeps its `.0`, so the column reads back as floats. opts: `sep`, and `header: false` to
leave out the names line; `writeCsv` also takes `compression` and `member` (see
[Compressed files](#compressed-files)).

```clay
df = DataFrame fromColumns(#{name: ["Ada", "Smith, J"], score: [3.0, nil]})
df toCsv print
```

```text
name,score
Ada,3.0
"Smith, J",
```

### Compressed files

`readCsv` reads gzip (`.gz`) files and zip archives, and `writeCsv` writes them, when the program
also imports the [zip brick](https://github.com/mseminatore/clay-zip). It is not a dependency of
this one: add it to a project that needs it, with
`clay bricks add github.com/mseminatore/clay-zip`. Without it, reading or writing a compressed
file raises an error that says to `import("zip")`; plain CSV files work the same either way.

```clay norun
import("zip")

df = DataFrame readCsv("sales.csv.gz")
df = DataFrame readCsv("export.zip")                        // the one file in the archive
df = DataFrame readCsv("export.zip", #{member: "q3.csv"})   // one of several
df writeCsv("out.csv.gz")                                   // gzip
df writeCsv("out.zip")                                      // an archive holding out.csv
```

- **Reading.** A file starting with gzip's or zip's signature is decompressed, whatever its name;
  `#{compression: "gzip"}` (or `"zip"`, `"none"`) says what it is instead. From a zip archive,
  `readCsv` reads its one file, not counting folders and the `__MACOSX/` files macOS adds. An
  archive holding several needs `member`; one holding none, or no file called `member`, raises.
- **Writing.** A name ending in `.gz` (any case) is written gzip-compressed, and one ending in
  `.zip` as an archive holding one CSV file, named after the archive without `.zip`:
  `out.zip` and `out.csv.zip` both hold `out.csv`. `member` names it instead, and `compression`
  overrides the name, as when reading. The other options are those of `toCsv`.

## SQLite

### `DataFrame query(db, sql)`

The rows a `SELECT` gives, as a frame. `NULL` is `nil`. A bad query raises `DbError`.

### `toDb(db, table, opts)`

Writes the rows to a table and returns the frame. `#{ifExists: ...}` says what to do when the
table is already there: `"fail"` (default) raises, `"replace"` drops it first, `"append"` adds the
rows to it.

A new table gets an `INTEGER`, `REAL` or `TEXT` column per column, from the dtypes. Booleans are
stored as 1 and 0 (and read back as integers); `nil`, `nan` and `inf` as `NULL`. Names and text are
quoted, so any column name works. Everything happens in one transaction: if SQLite rejects a row,
nothing is written and it raises.

```clay
db = Db open(":memory:")
people = DataFrame fromColumns(#{name: ["Ada", "Alan", "Grace"], age: [36, 41, 85]})
people toDb(db, "people")
(DataFrame query(db, "SELECT name FROM people WHERE age > 40")) col("name") toArray   // => [Alan, Grace]
people toDb(db, "people", #{ifExists: "append"})
(DataFrame query(db, "SELECT count(*) AS n FROM people")) col("n") at(0)   // => 6
db close
```

## With the ann and plot bricks

Neither brick is a dependency: these work when your program imports them.

### `toMatrix(names)`

The rows as Arrays of numbers, for ann's `train`, `fit` and `AnnData fromArray`; `names` picks the
columns (default all). Booleans become 1 and 0. A `nil` or a non-number raises, naming the column
and row: `dropNil` or `fillNil` first.

### `toAnn(opts)`

`[inputs, targets]`. `#{label: "Outcome"}` names the target column; the inputs are every other
column, or `features: [...]`. Targets are one-number rows, or with `oneHot: k`, rows of `k`
numbers with a 1 at the label (labels must be `0..k-1`).

```clay
df = DataFrame fromColumns(#{x1: [1, 2], x2: [3, 4], y: [0, 1]})
[x, y] = df toAnn(#{label: "y"})
x                              // => [[1, 3], [2, 4]]
y                              // => [[0], [1]]
[x, y] = df toAnn(#{label: "y", oneHot: 2})
y                              // => [[1, 0], [0, 1]]
```

### `plot(kind, opts)`

A chart drawn with the plot brick; `import("plot")` first, or it raises saying so. Returns the
`Plot` or axes it drew on.

| `kind` | Draws |
|--------|-------|
| `"line"` | a line per `y` column against `x` (default: the row numbers); `nil` leaves a gap |
| `"scatter"` | `x` against one `y` |
| `"bar"` | one `y` column as bars labelled with `x`'s values |
| `"hist"` | a histogram per `y` column (`nil`s left out); `bins` (default 10) |
| `"box"` | a box per `y` column |

- `y` is a column or an Array of them; by default every numeric column but `x`.
- `ax` draws on one of `Plot subplots`' axes instead of the current one.
- Every other option goes to the plot call: `color`, `alpha`, `marker`, `label`, ...
- Axis labels come from the column names, and several `y` columns get a legend.

```clay norun
import("plot")
df plot("line", #{x: "year", y: ["sales", "costs"]})
Plot savefig("trend.png")

[fig, axs] = Plot subplots(1, 2)
df plot("hist", #{y: "age", bins: 20, ax: axs at(0)})
df plot("scatter", #{x: "age", y: "income", alpha: 0.5, ax: axs at(1)})
```

## Converting and printing

| Method | Gives |
|--------|-------|
| `toRows` | an Array of Dicts, one per row |
| `toColumns` | a Dict of column name to Array |
| `==` | `true` when the other is a frame with the same column names, in the same order, and equal columns |
| `toString(maxRows)` | the frame as an aligned table; `println` uses it |

The table shows the row numbers and a header line. Text columns line up on the left, others on
the right; a float column shows whole numbers with `.0`. Past `maxRows` rows (default 10), it
shows the first and last half and the frame's size.

```clay
DataFrame fromColumns(#{n: 1..12, sq: (1..12) map { |i| i * i }}) println
```

```text
     n   sq
 0   1    1
 1   2    4
 2   3    9
 3   4   16
 4   5   25
...  ...  ...
 7   8   64
 8   9   81
 9  10  100
10  11  121
11  12  144
[12 rows x 2 columns]
```
