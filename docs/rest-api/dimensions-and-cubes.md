# Dimensions and cubes

This page shows how to build and change the structure of a model over the REST API: dimensions, hierarchies, elements, attributes and cubes. As a worked example, it builds the [sample model](../concepts/index.md#the-sample-model) from the [hands-on exercise](../concepts/exercise.md) with requests instead of a user interface.

If any terms are new, read [Cubes and dimensions](../concepts/cubes-and-dimensions.md) and [Elements and hierarchies](../concepts/elements-and-hierarchies.md) first. For URLs, sessions and errors, see [REST API basics](basics.md).

## How the objects fit together

The API mirrors TM1's own structure:

```text
Dimensions('Period')
└── Hierarchies('Period')
    ├── Elements('Jan'), Elements('Q1'), ...
    ├── Edges(ParentName='Q1',ComponentName='Jan'), ...
    ├── ElementAttributes('Code'), ...
    └── Subsets('Quarters'), ...

Cubes('Sales')
├── Dimensions  (ordered list)
├── Rules       (text)
└── Views('Default'), ...
```

Two ideas need a word of explanation:

- **Every dimension has at least one hierarchy**, and the main one has the same name as the dimension. Elements live in a hierarchy, not directly in the dimension, so element URLs always include `Hierarchies('<name>')`.
- **An edge is one parent-child link** in a hierarchy, with a weight. "Q1 has child Jan with weight 1" is one edge. Consolidations are built from edges.

## Create a dimension

You can create a dimension, its hierarchy, its elements and its edges in one request. This creates the **Region** dimension:

```text
POST /Dimensions
```

```json
{
  "Name": "Region",
  "Hierarchies": [
    {
      "Name": "Region",
      "Elements": [
        { "Name": "Total Region", "Type": "Consolidated" },
        { "Name": "North", "Type": "Numeric" },
        { "Name": "South", "Type": "Numeric" },
        { "Name": "East", "Type": "Numeric" },
        { "Name": "West", "Type": "Numeric" }
      ],
      "Edges": [
        { "ParentName": "Total Region", "ComponentName": "North", "Weight": 1 },
        { "ParentName": "Total Region", "ComponentName": "South", "Weight": 1 },
        { "ParentName": "Total Region", "ComponentName": "East", "Weight": 1 },
        { "ParentName": "Total Region", "ComponentName": "West", "Weight": 1 }
      ]
    }
  ]
}
```

The server returns **201 Created** and the new dimension.

Element `Type` is one of `Numeric`, `String` or `Consolidated`. If you leave it out, the element is numeric. `Weight` defaults to 1.

To create several dimensions in one request, send a JSON array of dimension objects instead of a single object.

!!! tip "Build Period the same way"
    The Period dimension has two levels of consolidation. List all 17 elements under `Elements`, then add one edge from each quarter to its three months, and one from `Full Year` to each quarter. TM1 works out the levels from the edges: Jan is level 0, Q1 level 1, Full Year level 2.

## Read a dimension

| What you want | Request |
| --- | --- |
| All dimension names | `GET /Dimensions?$select=Name` |
| Your own dimensions only | `GET /ModelDimensions()?$select=Name` |
| Elements with their type and level | `GET /Dimensions('Period')/Hierarchies('Period')/Elements?$select=Name,Type,Level` |
| Only leaf elements | `GET /Dimensions('Period')/Hierarchies('Period')/Elements?$filter=Level eq 0&$select=Name` |
| The children of Q1 | `GET /Dimensions('Period')/Hierarchies('Period')/Elements('Q1')/Components?$select=Name` |
| The parents of Jan | `GET /Dimensions('Period')/Hierarchies('Period')/Elements('Jan')/Parents?$select=Name` |
| All edges | `GET /Dimensions('Period')/Hierarchies('Period')/Edges` |

For example, the elements of the Product dimension:

```text
GET /Dimensions('Product')/Hierarchies('Product')/Elements?$select=Name,Type,Level
```

```json
{
  "value": [
    { "Name": "Total Product", "Type": "Consolidated", "Level": 1 },
    { "Name": "Bikes", "Type": "Numeric", "Level": 0 },
    { "Name": "Helmets", "Type": "Numeric", "Level": 0 },
    { "Name": "Gloves", "Type": "Numeric", "Level": 0 }
  ]
}
```

## Change a dimension

| Change | Request |
| --- | --- |
| Add an element | `POST /Dimensions('Product')/Hierarchies('Product')/Elements` with `{"Name": "Locks", "Type": "Numeric"}` |
| Add it to a consolidation | `POST /Dimensions('Product')/Hierarchies('Product')/Edges` with `{"ParentName": "Total Product", "ComponentName": "Locks", "Weight": 1}` |
| Change an element's type | `PATCH /Dimensions('Product')/Hierarchies('Product')/Elements('Locks')` with `{"Type": "Numeric"}` |
| Change a weight | `PATCH /Dimensions('Product')/Hierarchies('Product')/Edges(ParentName='Total Product',ComponentName='Locks')` with `{"Weight": 0}` |
| Remove from a consolidation | `DELETE /Dimensions('Product')/Hierarchies('Product')/Edges(ParentName='Total Product',ComponentName='Locks')` |
| Delete an element | `DELETE /Dimensions('Product')/Hierarchies('Product')/Elements('Locks')` |
| Delete a dimension | `DELETE /Dimensions('Product')` |

The `Edges` POST accepts a single edge object or an array of edges. Adding an edge that already exists returns 400.

!!! warning "Adding a child changes the parent's type"
    If you add an edge under a **numeric** element, TM1 doesn't refuse: it turns the parent into a consolidated element. Deleting the edge again does **not** turn it back. The element stays consolidated with no children, and any write to its cells fails with `CubeCellWriteStatusElementIsConsolidated`. To fix it, `PATCH` the element with `{"Type": "Numeric"}`.

!!! warning "Deleting an element deletes its data"
    Deleting an element removes every cube cell that uses it. There is no undo. A dimension that is used by a cube can't be deleted until the cube is deleted.

### Replacing a whole hierarchy

To rebuild a hierarchy in one step, `PATCH` the hierarchy with its complete `Elements` and `Edges` lists:

```text
PATCH /Dimensions('Region')/Hierarchies('Region')
```

The body has the same shape as the `Hierarchies` entry in the create example above.

## Attributes

An **attribute** stores extra information against each element (see [Attributes](../concepts/elements-and-hierarchies.md#attributes)). First define the attribute on the hierarchy, then write its values.

To add the `Code` alias from Part 3 of the exercise:

```text
POST /Dimensions('Product')/Hierarchies('Product')/ElementAttributes
```

```json
{ "Name": "Code", "Type": "Alias" }
```

`Type` is `Numeric`, `String` or `Alias`.

Attribute values are stored in a [control cube](../concepts/database-objects.md#control-objects) called `}ElementAttributes_Product`, with two dimensions: `Product` and `}ElementAttributes_Product`, whose elements are the attribute names. To set a value, write to that cube in the same way as any other cube (see [Writing cells by address](reading-and-writing-cells.md#writing-cells-by-address)):

```text
POST /Cubes('}ElementAttributes_Product')/tm1.Update
```

```json
[
  {
    "Cells": [
      {
        "Tuple": [
          { "@odata.id": "Dimensions('Product')/Hierarchies('Product')/Elements('Bikes')" },
          { "@odata.id": "Dimensions('}ElementAttributes_Product')/Hierarchies('}ElementAttributes_Product')/Elements('Code')" }
        ]
      }
    ],
    "Value": "P-100"
  }
]
```

Add one item to the array for each element. You can't set attribute values by patching the element: `PATCH .../Elements('Bikes')` with an `Attributes` body returns 400 ("Cannot modify Attributes property during Element PATCH").

To read attribute values, select them: `GET /Dimensions('Product')/Hierarchies('Product')/Elements?$select=Name,Attributes`. An alias that hasn't been given a value reads as the element's own name.

Once an element has an alias, you can use the alias in URLs: `Elements('P-100')` finds Bikes.

Alias values must be unique in the dimension, and can't be the same as an element name. Writing a duplicate alias value returns 400 (`StringCellUpdateError`), and creating an element whose name is already an alias returns 400 ("An element with alias "P-100" already exists").

## Create a cube

A cube is created from existing dimensions. Each dimension is given as a **reference**: an object holding only `@odata.id`, the dimension's URL. List them in the cube's dimension order:

```text
POST /Cubes
```

```json
{
  "Name": "Sales",
  "Dimensions": [
    { "@odata.id": "Dimensions('Version')" },
    { "@odata.id": "Dimensions('Year')" },
    { "@odata.id": "Dimensions('Period')" },
    { "@odata.id": "Dimensions('Region')" },
    { "@odata.id": "Dimensions('Product')" },
    { "@odata.id": "Dimensions('Sales Measure')" }
  ]
}
```

An object containing only `@odata.id` means "link to this existing object" rather than "create a new one". The order of the list is the order of the cube's dimensions, and you can't change it later without rebuilding the cube.

!!! note "The older `@odata.bind` form"
    You will often see the same request written in the OData 4.0 form, `"Dimensions@odata.bind": ["Dimensions('Version')", ...]`, a plain list of URLs. TM1 v12 accepts both. This book uses the reference form, which comes from OData 4.01. Keep the `odata.` prefix: the 4.01 short forms `{"@id": ...}` and `Dimensions@bind` are rejected with 400.

You can also add `"Rules"` to the body to create the cube with rules in place.

## Cube rules

A cube's [rules](../rules/index.md) are a single text property, `Rules`. To read them:

```text
GET /Cubes('Sales')?$select=Rules
```

To replace them, send the whole rule text:

```text
PATCH /Cubes('Sales')
```

```json
{
  "Rules": "SKIPCHECK;\n['Revenue'] = N: ['Units'] * ['Price'];\nFEEDERS;\n['Units'] => ['Revenue'];\n"
}
```

Line breaks in the rule text are written as `\n` inside the JSON string.

!!! warning "Saving rules doesn't check them"
    The `PATCH` succeeds even if the rules contain a syntax error: the broken text is saved as the cube's rules. Always check rules after saving them:

    ```text
    POST /Cubes('Sales')/tm1.CheckRules
    ```

    The response lists any errors, with the line number and the problem:

    ```json
    {
      "value": [
        { "LineNumber": 1, "Message": "Syntax error on or before: \n * ;\n missing right square bracket" }
      ]
    }
    ```

    An empty `value` list means the rules are valid.

## Other cube requests

| Task | Request |
| --- | --- |
| List your cubes | `GET /ModelCubes()?$select=Name` |
| A cube's dimensions, in order | `GET /Cubes('Sales')/Dimensions?$select=Name` |
| When data or structure last changed | `GET /Cubes('Sales')?$select=LastDataUpdate,LastSchemaUpdate` |
| Clear all data in a cube | `POST /Cubes('Sales')/tm1.ResetCube` with body `{}` |
| Delete a cube | `DELETE /Cubes('Sales')` |

!!! warning
    `tm1.ResetCube` empties the whole cube immediately. Use it only on a development database, or when you mean to reload everything.

## Gotchas

| Symptom | Cause |
| --- | --- |
| 404 on an element you can see | The URL is missing `Hierarchies('<name>')`, or the element name isn't encoded. |
| 400 creating edges | One of the elements doesn't exist yet, or the edge already exists. |
| Writes to an element fail with `ElementIsConsolidated` | The element became consolidated when a child was added under it. `PATCH` it back to `{"Type": "Numeric"}`. |
| 400 on a new element name | The name is already used by another element or alias, or contains a forbidden character. See [Naming objects](basics.md#naming-objects-in-urls). |
| 400 when setting an attribute | You patched the element. Write to the `}ElementAttributes_<dimension>` cube instead. |
| 400 `DimensionIsBeingUsedByCube` | You tried to delete a dimension a cube still uses. |
| Cube values are wrong after a rules change | The rules were saved with an error. Run `tm1.CheckRules`. |
| New cube has dimensions in the wrong order | The `Dimensions` list sets the order. Delete and recreate the cube. |
| 400 "Missing Dimension name" creating a cube | A dimension reference uses `@id` instead of `@odata.id`. |

??? question "1. Why does an element URL include a hierarchy?"
    Elements belong to a hierarchy, not directly to the dimension. A dimension can have several hierarchies, so the URL has to say which one.

??? question "2. How do you make Locks count towards Total Product?"
    Add an edge: `POST .../Hierarchies('Product')/Edges` with `{"ParentName": "Total Product", "ComponentName": "Locks", "Weight": 1}`.

??? question "3. What does `{ "@odata.id": "Dimensions('Region')" }` mean in the body that creates a cube?"
    It is a reference: it links the cube to the existing Region dimension instead of creating a new one. The order of the references becomes the cube's dimension order.

!!! example "Try it"
    Create a dimension called `Channel` with elements `Retail`, `Online` and a consolidation `Total Channel`, then read it back with `$select=Name,Type,Level`. Delete it when you're done.
