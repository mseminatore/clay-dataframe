# Guide

[← Back to the README](../README.md) · [Series](series.md) · [DataFrame](dataframe.md) · [Groups and random numbers](groups.md) · [Coming from pandas](coming-from-pandas.md)

A walk through a small analysis: load a file, look at it, clean it, ask it questions, combine it
with another table, save the results, and get it ready for a model. Each step builds on the ones
before, like cells in a notebook. Every method used here is described in full in the reference
pages.

- [Loading data](#loading-data)
- [A first look](#a-first-look)
- [Cleaning](#cleaning)
- [Selecting rows and columns](#selecting-rows-and-columns)
- [New columns](#new-columns)
- [Grouping and summarizing](#grouping-and-summarizing)
- [Combining tables](#combining-tables)
- [Sorting and the top N](#sorting-and-the-top-n)
- [Saving](#saving)
- [Getting data ready for a model](#getting-data-ready-for-a-model)
- [Charts](#charts)

## Loading data

A shop's orders, as a semicolon-separated file would hold them. In a program you'd write
`DataFrame readCsv("orders.csv", #{sep: ";"})`; here the text is inline so the guide runs as it
is.

```clay
import("dataframe")

text = "order;customer;product;qty;price;rush
1001;C1;widget;2;9.99;no
1002;C2;gadget;1;24.5;yes
1003;C1;gizmo;-1;14.0;no
1004;C3;widget;5;9.99;no
1005;C2;widget;;9.99;yes
1006;C4;gadget;3;24.5;no
1007;C3;gizmo;2;NA;no
1008;C1;gadget;1;24.5;yes
"
orders = DataFrame parseCsv(text, #{sep: ";"})
orders shape                  // => [8, 6]
```

Each column's type is worked out from its text: `qty` holds whole numbers, `price` decimals.
The empty field and `NA` are read as `nil`, a missing value.

## A first look

```clay continue
orders types                  // => {order: int, customer: string, product: string, qty: int, price: float, rush: string}
orders info println
```

```text
8 rows, 6 columns
  order     int     0 nil
  customer  string  0 nil
  product   string  0 nil
  qty       int     1 nil
  price     float   1 nil
  rush      string  0 nil
```

`head`, `tail` and `describe` show more:

```clay continue
orders head(3) println
```

```text
   order  customer  product  qty  price  rush
0   1001  C1        widget     2   9.99  no
1   1002  C2        gadget     1   24.5  yes
2   1003  C1        gizmo     -1   14.0  no
```

## Cleaning

Three problems show up: a negative quantity (an error in the data), the missing values, and a
`rush` column of `yes`/`no` text that would be more useful as booleans.

Mark the bad quantity as missing, then turn `rush` into booleans:

```clay continue
orders = orders withColumn("qty", orders col("qty") map { |q| (q < 0) ifTrue { nil } ifFalse { q } })
orders = orders cast(#{rush: "bool"})
orders col("qty") toArray     // => [2, 1, nil, 5, nil, 3, 2, 1]
orders col("rush") toArray    // => [false, true, false, false, true, false, false, true]
```

A missing price can be filled from the other orders of the same product, since every widget
costs the same. Build a lookup of each product's price with `groupBy`, then fill the gaps:

```clay continue
prices = orders groupBy("product") max
prices println
```

```text
   product  order  qty  price
0  gadget    1008    3   24.5
1  gizmo     1007    2   14.0
2  widget    1005    5   9.99
```

```clay continue
priceOf = Dict clone
prices each { |row, i| priceOf set(row get("product"), row get("price")) }
orders = orders withColumn("price", { |r| r get("price") ?? (priceOf get(r get("product"))) })
orders col("price") nilCount  // => 0
```

The missing quantities can't be recovered, so drop those orders:

```clay continue
orders = orders dropNil(#{cols: ["qty"]})
orders rows                   // => 6
```

## Selecting rows and columns

`col` gives one column as a Series; `select` and `drop` keep or remove columns. A comparison of a
column gives a *mask*, a column of `true`/`false`, and `where` keeps the rows where it's `true`.
Combine masks with `&` and `|`, each comparison in parentheses:

```clay continue
(orders where(orders col("qty") >= 2)) col("order") toArray      // => [1001, 1004, 1006, 1007]

widgets = orders col("product") eq("widget")
(orders where(widgets & (orders col("qty") > 2))) col("order") toArray   // => [1004]

(orders where(orders col("rush"))) col("customer") toArray       // => [C2, C1]
```

For tests a mask can't express, `filter` takes a block given each row as a Dict:

```clay continue
(orders filter { |r| (r get("product")) startsWith("g") }) rows   // => 4
```

## New columns

Arithmetic on columns works on every row at once. Clay's floats are 32-bit, so a sum like
`5 * 9.99` comes out as `49.949997`; rounding money to cents with `round(2)` keeps it tidy:

```clay continue
orders = orders withColumn("total", (orders col("qty") * orders col("price")) round(2))
orders select(["order", "qty", "price", "total"]) println
```

```text
   order  qty  price  total
0   1001    2   9.99  19.98
1   1002    1   24.5   24.5
2   1004    5   9.99  49.95
3   1006    3   24.5   73.5
4   1007    2   14.0   28.0
5   1008    1   24.5   24.5
```

## Grouping and summarizing

The total spent by each customer, and how many orders they placed:

```clay continue
byCustomer = orders groupBy("customer") agg(#{total: "sum", order: "count"})
byCustomer println
```

```text
   customer  total  order
0  C1        44.48      2
1  C2         24.5      1
2  C3        77.95      2
3  C4         73.5      1
```

How often each product was ordered:

```clay continue
orders valueCounts("product") println
```

```text
   product  count
0  gadget       3
1  widget       2
2  gizmo        1
```

`valueCounts` puts the most frequent first.

## Combining tables

The customers live in another table. `join` matches the rows on a key column:

```clay continue
customers = DataFrame fromColumns(#{customer: ["C1", "C2", "C3"], region: ["north", "south", "north"]})
withRegion = orders join(customers, #{on: "customer", how: "left"})
withRegion col("region") toArray        // => [north, south, north, nil, north, north]
```

`how: "left"` keeps every order, even C4's, which has no customer record: its region is `nil`.
The default, `"inner"`, would have dropped it.

Then sales per region:

```clay continue
(withRegion dropNil(#{cols: ["region"]}) groupBy("region") sum) select(["region", "total"]) println
```

```text
   region   total
0  north   122.43
1  south     24.5
```

## Sorting and the top N

```clay continue
top = (orders sort("total", #{desc: true})) head(3)
top col("order") toArray                // => [1006, 1004, 1007]
```

`sort` takes several columns too: `sort(["customer", "total"], #{desc: [false, true]})` orders by
customer, then by total, largest first, within each customer.

## Saving

```clay continue
orders select(["order", "total"]) toCsv print
```

```text
order,total
1001,19.98
1002,24.5
1004,49.95
1006,73.5
1007,28.0
1008,24.5
```

`writeCsv("orders-clean.csv")` writes the same text to a file, and `readCsv` reads it back as the
same frame. For SQLite:

```clay continue
db = Db open(":memory:")
orders toDb(db, "orders")
(DataFrame query(db, "SELECT customer, SUM(total) AS spent FROM orders GROUP BY customer ORDER BY spent DESC")) col("customer") toArray   // => [C3, C4, C1, C2]
db close
```

## Getting data ready for a model

The usual steps before training: shuffle and split the rows, scale the inputs with statistics from
the training rows only, and hand the inputs and targets to the model.

```clay
import("dataframe")

df = DataFrame fromColumns(#{
    x1: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    x2: [10, 8, 9, 7, 6, 5, 3, 4, 2, 1],
    y: [0, 0, 0, 0, 0, 1, 1, 1, 1, 1]
})

// 80% to train on, 20% to test with; the seed makes the shuffle repeatable
[train, test] = (df shuffle(#{seed: 1})) split(0.8)

// scale the inputs with the training rows' mean and std, applied to both
feats = ["x1", "x2"]
mu = train select(feats) mean
sd = train select(feats) std(0)
train = train standardize(#{mean: mu, std: sd})
test = test standardize(#{mean: mu, std: sd})

[xTrain, yTrain] = train toAnn(#{label: "y"})
[xTest, yTest] = test toAnn(#{label: "y"})
[xTrain size, xTest size]               // => [8, 2]
```

Computing `mu` and `sd` on the training rows alone keeps the test rows unseen: their statistics
don't leak into the model. With the ann brick, `xTrain` and `yTrain` go straight to `train` or
`fit`:

```clay norun
import("ann")
net = Ann network(#{"loss": "cross_entropy"})
net input(2)
net dense(4, "relu")
net output(1, "sigmoid")
net train(xTrain, yTrain)
```

## Charts

With the plot brick imported, `plot` draws a column or two:

```clay norun
import("plot")
orders plot("bar", #{x: "order", y: "total", color: "steelblue"})
Plot savefig("totals.png")

[fig, axs] = Plot subplots(1, 2, #{figsize: [9, 3.5]})
orders plot("hist", #{y: "total", bins: 5, ax: axs at(0)})
orders plot("scatter", #{x: "qty", y: "total", ax: axs at(1)})
fig savefig("orders.png")
```
