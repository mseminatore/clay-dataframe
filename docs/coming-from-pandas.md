# Coming from pandas

[← Back to the README](../README.md) · [Series](series.md) · [DataFrame](dataframe.md) · [Groups and random numbers](groups.md) · [Guide](guide.md)

The dataframe brick follows pandas where it can, so most of what you know carries over. This page
maps common pandas code to Clay, then lists the differences that matter.

## Side by side

In the Clay column, `df` is a DataFrame and `s` a Series, as in the pandas one.

| pandas | Clay |
|--------|------|
| `pd.DataFrame({"a": [1, 2], "b": ["x", "y"]})` | `DataFrame fromColumns(#{a: [1, 2], b: ["x", "y"]})` |
| `pd.DataFrame(list_of_dicts)` | `DataFrame fromRows(arrayOfDicts)` |
| `pd.Series([1, 2], name="a")` | `Series new([1, 2], "a")` |
| `pd.read_csv("f.csv")` | `DataFrame readCsv("f.csv")` |
| `pd.read_csv("f.csv", sep=";")` | `DataFrame readCsv("f.csv", #{sep: ";"})` |
| `pd.read_csv(f, header=None, names=[...])` | `DataFrame readCsv(f, #{header: false, names: [...]})` |
| `pd.read_csv(f, dtype={"zip": str})` | `DataFrame readCsv(f, #{types: #{zip: "string"}})` |
| `df.to_csv("f.csv", index=False)` | `df writeCsv("f.csv")` |
| `pd.read_csv("f.csv.gz")`, `pd.read_csv("f.zip")` | `DataFrame readCsv("f.csv.gz")`, with `import("zip")` (the [zip brick](https://github.com/mseminatore/clay-zip)) |
| `pd.read_csv(zipfile.ZipFile("f.zip").open("a.csv"))` | `DataFrame readCsv("f.zip", #{member: "a.csv"})` |
| `df.to_csv("f.csv.gz", index=False)` | `df writeCsv("f.csv.gz")`, with `import("zip")` |
| `pd.read_sql(sql, con)` | `DataFrame query(db, sql)` |
| `df.to_sql("t", con, if_exists="append")` | `df toDb(db, "t", #{ifExists: "append"})` |
| `df.shape`, `len(df)` | `df shape`, `df rows` |
| `df.columns`, `df.dtypes` | `df names`, `df types` |
| `df.head()`, `df.tail(3)` | `df head`, `df tail(3)` |
| `df.info()`, `df.describe()` | `df info`, `df describe` |
| `df["a"]` | `df col("a")` |
| `df[["a", "b"]]` | `df select(["a", "b"])` |
| `df.drop(columns=["a"])` | `df drop("a")` |
| `df.rename(columns={"a": "b"})` | `df rename(#{a: "b"})` |
| `df.iloc[2]` | `df row(2)` (a Dict) |
| `df.iloc[2:5]` | `df slice(2, 5)` |
| `df[df.age > 40]` | `df where(df col("age") > 40)` |
| `df[(df.a > 1) & (df.b < 5)]` | `df where((df col("a") > 1) & (df col("b") < 5))` |
| `df[df.team == "a"]` | `df where(df col("team") eq("a"))` |
| `df[df.team.isin(["a", "b"])]` | `df where(df col("team") isIn(["a", "b"]))` |
| `df.query(...)`, `df[df.apply(f, axis=1)]` | `df filter { \|row\| ... }` |
| `df.assign(c=df.a * 2)`, `df["c"] = df.a * 2` | `df withColumn("c", df col("a") * 2)` |
| `df.apply(f, axis=1)` | `df withColumn("c", { \|row\| ... })` |
| `s.map(f)`, `s.apply(f)` | `s map { \|v\| ... }` |
| `s.astype(float)` | `s cast("float")` |
| `s.str.lower()`, `s.str.strip()`, `s.str.len()` | `s str lower`, `s str trim`, `s str length` |
| `s.str.contains("x", regex=False)`, `s.str.startswith("x")` | `s str contains("x")`, `s str startsWith("x")` |
| `s.str.contains(r"^\d+$")` | `s str matches("^[0-9]+$")` |
| `s.str.extract(r"(\d+)")[0]` | `s str extract("[0-9]+")` (the whole match: no groups) |
| `s.str.split("-").str[0]`, `s.str[:3]` | `s str split("-") str get(0)`, `s str slice(0, 3)` |
| `s.str.zfill(5)` | `s str padLeft(5, "0")` |
| `df.isna().sum()` | `df info`, or `s nilCount` per column |
| `df.fillna(0)`, `df.fillna(df.mean())` | `df fillNil(0)`, `df fillNil(df mean)` or `df fillNil(#{strategy: "mean"})` |
| `df.ffill()`, `df.bfill()` | `df fillNil(#{method: "forward"})`, `df fillNil(#{method: "backward"})` |
| `df.ffill(limit=2)` | `df fillNil(#{method: "forward", limit: 2})` |
| `df.interpolate()` | `df interpolate` (gaps after the last value stay `nil`) |
| `df["x"].fillna(df.groupby("g")["x"].transform("median"))` | `df fillNil(#{strategy: "median", by: "g", cols: ["x"]})` |
| `df.mode().iloc[0]` | `df mode` (ties: first to appear, not smallest) |
| `df.dropna()`, `df.dropna(subset=["a"])` | `df dropNil`, `df dropNil(#{cols: ["a"]})` |
| `df.replace(0, np.nan)` | `df replace(0, nil)` |
| `df.sort_values("a", ascending=False)` | `df sort("a", #{desc: true})` |
| `df.sort_values(["a", "b"], ascending=[True, False])` | `df sort(["a", "b"], #{desc: [false, true]})` |
| `df.groupby("t").mean()` | `df groupBy("t") mean` |
| `df.groupby("t").size()` | `df groupBy("t") size` |
| `df.groupby("t").agg({"a": ["min", "max"]})` | `df groupBy("t") agg(#{a: ["min", "max"]})` |
| `df.groupby("t").get_group("x")` | `df groupBy("t") get("x")` |
| `s.value_counts()` | `s valueCounts` |
| `s.unique()`, `s.nunique()` | `s unique`, `s nunique` |
| `pd.merge(a, b, on="k", how="left")` | `a join(b, #{on: "k", how: "left"})` |
| `pd.merge(a, b, left_on="x", right_on="y")` | `a join(b, #{leftOn: "x", rightOn: "y"})` |
| `pd.concat([a, b])` | `a concat(b)` |
| `df.melt(id_vars=["k"], var_name="v", value_name="x")` | `df melt(#{id: "k", varName: "v", valueName: "x"})` |
| `df.pivot(index="k", columns="c", values="x")` | `df pivot(#{index: "k", columns: "c", values: "x"})` |
| `df.pivot_table(index="k", columns="c", values="x", aggfunc="sum")` | `df pivot(#{index: "k", columns: "c", values: "x", agg: "sum"})` |
| `df.sample(frac=1, random_state=42)` | `df shuffle(#{seed: 42})` |
| `df.sample(n=10, random_state=1)` | `df sample(10, #{seed: 1})` |
| `train_test_split(df, test_size=0.2)` | `(df shuffle(#{seed: 1})) split(0.8)` |
| `StandardScaler().fit_transform(...)` | `df standardize` |
| `MinMaxScaler().fit_transform(...)` | `df normalize` |
| `df.to_numpy()`, `df.values.tolist()` | `df toMatrix` |
| `df.to_dict("records")`, `df.to_dict("list")` | `df toRows`, `df toColumns` |
| `s.tolist()` | `s toArray` |
| `s.cumsum()`, `s.diff()`, `s.shift(1)` | `s cumsum`, `s diff`, `s shift(1)` |
| `s.quantile(0.9)`, `s.std(ddof=0)` | `s quantile(0.9)`, `s std(0)` |
| `df.plot.scatter(x="a", y="b")` | `df plot("scatter", #{x: "a", y: "b"})` (with the plot brick) |

## Differences that matter

**No row index.** Rows are numbered `0..rows-1`, always: `sort`, `where` and `take` renumber them.
There is no `set_index`, `loc` or index alignment; arithmetic between two Series pairs values by
position. To look rows up by a key, use `join`, `where(col eq(key))`, or `groupBy(...) get(key)`.

**`==` is not elementwise.** `s == other` compares two Series whole and gives one `true` or
`false`, so it works in conditions and tests. For an elementwise mask, write `s eq(value)` (and
`s ne(value)`). The ordering operators `<`, `>`, `<=`, `>=` are elementwise, as in pandas.

**`nil` instead of `NaN`.** A missing value is `nil` in every column type, including integer and
text columns, which keep their type. Reductions skip it; comparisons treat it as false; `join`
never matches on it; `groupBy` makes it a group of its own (pandas drops it by default).

**Every operation returns a new object.** There is no `inplace=True`, no `df["c"] = ...`
assignment, and no chained-assignment warning: write `df = df withColumn(...)`.

**Options are Dicts.** Keyword arguments become a Dict as the last argument:
`sort("a", #{desc: true})`.

**Masks need parentheses.** `&` and `|` bind tighter than comparisons, as in pandas:
`(s > 1) & (s < 5)`.

**`/` divides as floats**, as in pandas: `Series new([7]) / 2` is `3.5`. `intDiv` truncates.

**32-bit floats.** Clay's floats have about 7 significant digits, so `mean` prints `63.666668` where
pandas prints `63.666667`. Integers are exact (62 bits).

**`std` takes `ddof` as an argument**: `s std` is the sample's (as pandas), `s std(0)` the
population's. `standardize` uses the population's, as scikit-learn does.

**Types.** dtypes are `"int"`, `"float"`, `"string"`, `"bool"`, `"object"` (mixed) and `"nil"` (all
missing). There are no date/time, category or nullable-integer types; dates are text (ISO dates
sort correctly as text).

**Not here (yet).** Pivot tables, rolling windows, multi-level indexes, `apply` over groups that
returns frames, and reading Excel, JSON or Parquet.
