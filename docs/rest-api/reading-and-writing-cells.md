# Reading and writing cells

This page shows how to get numbers out of a cube and put numbers in over the REST API. Reading uses MDX queries or saved views, which return a **cellset**. Writing can go straight to a cube by cell address, or through a cellset you already have.

The examples use the **Sales** cube with the January data from [Part 5 of the hands-on exercise](../concepts/exercise.md#part-5-enter-data-and-watch-totals):

| Actual, 2026, Jan, Bikes | Units | Price |
| --- | --- | --- |
| North | 10 | 500 |
| South | 20 | 450 |

## Reading with MDX

**MDX** (Multidimensional Expressions) is the query language for cubes. An MDX query says which elements go on the columns, which on the rows, and which fixed elements to use for the other dimensions (the `WHERE` clause). See [Views and subsets](../concepts/views-and-subsets.md) for the ideas behind it.

To run a query, send it to `ExecuteMDX`:

```text
POST /ExecuteMDX?$expand=Cells($select=Ordinal,Value)
```

```json
{
  "MDX": "SELECT {[Sales Measure].[Sales Measure].[Units], [Sales Measure].[Sales Measure].[Price]} ON COLUMNS, {[Region].[Region].[North], [Region].[Region].[South]} ON ROWS FROM [Sales] WHERE ([Version].[Version].[Actual], [Year].[Year].[2026], [Period].[Period].[Jan], [Product].[Product].[Bikes])"
}
```

The server returns **201 Created** and the result:

```json
{
  "ID": "Xy7_example_id",
  "Cells": [
    { "Ordinal": 0, "Value": 10 },
    { "Ordinal": 1, "Value": 500 },
    { "Ordinal": 2, "Value": 20 },
    { "Ordinal": 3, "Value": 450 }
  ]
}
```

Your `ID` will be different.

### Finding a cell by its ordinal

The cells come back as one flat list. Each cell's **ordinal** is its position, counting from 0, reading across the columns first and then down the rows, like reading a page:

| | Units (column 0) | Price (column 1) |
| --- | --- | --- |
| **North** (row 0) | ordinal 0 | ordinal 1 |
| **South** (row 1) | ordinal 2 | ordinal 3 |

So: **ordinal = row × number of columns + column**. South Price is row 1, column 1: 1 × 2 + 1 = 3.

### Getting the row and column labels

The cells alone don't say which element they belong to. To get the labels as well, expand the **axes**. Axis 0 is the columns and axis 1 the rows:

```text
POST /ExecuteMDX?$expand=Axes($expand=Tuples($expand=Members($select=Name))),Cells($select=Ordinal,Value,FormattedValue)
```

The response then includes:

```json
"Axes": [
  { "Ordinal": 0, "Cardinality": 2, "Tuples": [
      { "Ordinal": 0, "Members": [ { "Name": "Units" } ] },
      { "Ordinal": 1, "Members": [ { "Name": "Price" } ] } ] },
  { "Ordinal": 1, "Cardinality": 2, "Tuples": [
      { "Ordinal": 0, "Members": [ { "Name": "North" } ] },
      { "Ordinal": 1, "Members": [ { "Name": "South" } ] } ] }
]
```

`Cardinality` is the number of tuples on the axis. A **tuple** is one position on an axis: here a single element, but if you nest two dimensions on the rows, each tuple has two members.

### Useful cell properties

| Property | Meaning |
| --- | --- |
| `Value` | The raw value: a number, a string, or `null` for an empty cell |
| `FormattedValue` | The value formatted for display, as a string |
| `Consolidated` | The cell is a [consolidated cell](../concepts/cells-and-calculation.md#consolidated-cells) |
| `RuleDerived` | The value comes from a [rule](../concepts/cells-and-calculation.md) |
| `Updateable` | A number that encodes whether and how the cell can be written |

Ask for the ones you need with `$select`, for example `Cells($select=Ordinal,Value,RuleDerived)`.

An empty numeric cell has `Value` `null` but `FormattedValue` `"0.00"`. If your code needs to tell "empty" from "zero", use `Value`.

### Large results

A big query can return many thousands of cells. Two ways to keep responses manageable:

- **Count first.** `POST /ExecuteMDX?$expand=Cells/$count` returns only the number of cells.
- **Read in pages.** Run the query without expanding cells, then read the cells in blocks: `GET /Cellsets('<id>')/Cells?$select=Ordinal,Value&$top=10000&$skip=0`, then `$skip=10000`, and so on.

`NON EMPTY` in the MDX removes rows or columns that are entirely empty, which often makes results much smaller:

```text
SELECT NON EMPTY {...} ON COLUMNS, NON EMPTY {...} ON ROWS FROM [Sales] WHERE (...)
```

## Cellsets

The `ID` in the response identifies a **cellset**: the result of the query, held on the server. While it exists you can read it again or write through it.

| Task | Request |
| --- | --- |
| Read it again | `GET /Cellsets('<id>')?$expand=Cells($select=Ordinal,Value)` |
| Read one cell | `GET /Cellsets('<id>')/Cells(3)` |
| Delete it | `DELETE /Cellsets('<id>')` |

A cellset is a **snapshot**: it holds the values as they were when the query ran. Reading it again doesn't show later changes, even changes you made through the cellset itself. To see current values, run the query again.

A cellset uses memory on the server until it is deleted. Don't rely on the server to clean up when your session ends: **delete cellsets yourself when you've finished with them**, especially in scripts that run many queries.

!!! note
    A cellset ID can stop working before you delete it, for example when [sandboxes are created or deleted](sandboxes.md#effect-on-cellset-ids). If you get a 404 for a cellset, run the query again.

## Reading a saved view

A [view](../concepts/views-and-subsets.md) saved on the cube can be run like a query:

```text
POST /Cubes('Sales')/Views('Default')/tm1.Execute?$expand=Cells($select=Ordinal,Value)
```

The response is a cellset, exactly as for `ExecuteMDX`. Use `PrivateViews` instead of `Views` for one of your own private views.

To list a cube's views: `GET /Cubes('Sales')/Views?$select=Name`.

## Writing cells by address

The simplest way to write is to name each cell by its full address: one element from every dimension, **in the cube's dimension order**. Use the cube's `tm1.Update` action:

```text
POST /Cubes('Sales')/tm1.Update
```

```json
[
  {
    "Cells": [
      {
        "Tuple": [
          { "@odata.id": "Dimensions('Version')/Hierarchies('Version')/Elements('Actual')" },
          { "@odata.id": "Dimensions('Year')/Hierarchies('Year')/Elements('2026')" },
          { "@odata.id": "Dimensions('Period')/Hierarchies('Period')/Elements('Jan')" },
          { "@odata.id": "Dimensions('Region')/Hierarchies('Region')/Elements('East')" },
          { "@odata.id": "Dimensions('Product')/Hierarchies('Product')/Elements('Bikes')" },
          { "@odata.id": "Dimensions('Sales Measure')/Hierarchies('Sales Measure')/Elements('Units')" }
        ]
      }
    ],
    "Value": "8"
  }
]
```

The server returns **204 No Content**.

Points to note:

- Each element in the `Tuple` is a **reference**: an object holding only `@odata.id`, the element's URL. The older form `"Tuple@odata.bind": ["Dimensions('Version')/...", ...]` also works; see [Create a cube](dimensions-and-cubes.md#create-a-cube).
- The body is an **array**. Add more items to write several cells in one request.
- `Value` can be a string (`"8"`) or a number (`8`). Strings work for every cell type, so they are the safer habit.
- The address must list every dimension, in order. A missing dimension returns 400 ("Invalid number of dimensions specified"); a misspelt element returns 404.

## Writing through a cellset

If you already have a cellset, for example because you are showing the query to a user and they edit it, you can write by ordinal instead of by address:

```text
PATCH /Cellsets('<id>')/Cells
```

```json
[
  { "Ordinal": 0, "Value": 12 },
  { "Ordinal": 2, "Value": 25 }
]
```

This changes North Units to 12 and South Units to 25. The server returns **204 No Content**.

`POST /Cellsets('<id>')/tm1.UpdateCells` does the same job, with a body of the form `{"Updates": [{"Ordinal": 0, "Value": "12"}]}`.

Remember that the cellset is a snapshot: after the write, reading the same cellset still shows the old values. Run the query again to see the new ones.

## What you can and can't write

| Cell | Can you write it? |
| --- | --- |
| Leaf numeric or string cell | Yes, if you have write access |
| Cell calculated by a rule | No. Returns 400 `CubeCellWriteStatusRuleApplies`. |
| Consolidated cell | Not directly: a plain write returns 400 `CubeCellWriteStatusElementIsConsolidated`. Use [spreading](../concepts/cells-and-calculation.md#consolidated-cells), which shares the value out to the leaf cells below it. |
| Cell you don't have write access to | No, returns 400 |

A value of the wrong type, such as `"abc"` for a numeric cell, returns 400.

The `RuleDerived`, `Consolidated` and `Updateable` [cell properties](#useful-cell-properties) tell you in advance which cells can be written.

After a write, consolidations and rules that depend on the cell update straight away. If you read Units for `Total Region` after the writes above, the total includes the new values.

## Gotchas

| Symptom | Cause |
| --- | --- |
| Cells come back with values you don't expect | You mixed up the ordinal order. Columns vary fastest. |
| `ExecuteMDX` returns 400 | The MDX syntax is invalid. The message says where parsing failed. |
| A row or column is missing, with no error | An element name in the MDX is misspelt. TM1 leaves out members it can't find instead of failing. |
| `tm1.Update` returns 400 | The address doesn't list every dimension, or the cell is consolidated or rule-calculated. |
| `tm1.Update` returns 404 | An element name in the address is wrong. |
| Re-reading a cellset doesn't show your write | Cellsets are snapshots. Run the query again. |
| A cellset ID returns 404 | It was deleted, or a sandbox change invalidated it. Run the query again. |
| Server memory grows while a script runs | The script isn't deleting its cellsets. |

??? question "1. A query has 3 columns and 4 rows. What is the ordinal of the cell in row 2, column 1?"
    2 × 3 + 1 = 7.

??? question "2. Why must you delete cellsets?"
    Each cellset is held on the server, using memory, until it is deleted. Scripts that run many queries without deleting them use more and more memory.

??? question "3. You want to load 500 numbers from a file. Which write method fits best?"
    `POST /Cubes('Sales')/tm1.Update` with 500 items in the array. You don't need a cellset, and one request is much faster than 500. For very large loads, a [TurboIntegrator](../turbointegrator/index.md) process is usually better still.

!!! example "Try it"
    Run the MDX query above against your Sales cube. Then write `8` to East Bikes Units with `tm1.Update`, run the query again with East added to the rows, and check the value.
