# REST API basics

This page covers what every REST request to TM1 v12 has in common: the URL, signing in, the query options for shaping responses, naming rules and errors. The other pages in this chapter build on it.

The TM1 REST API follows the **OData** standard, version 4.0. OData is a set of conventions for REST APIs: how URLs name objects, how you filter and expand results, and what JSON responses look like. You don't need to know OData to start, but the terms on this page come from it.

!!! warning "OData 4.01 is only partly supported"
    OData 4.01 is a later version of the standard. TM1 v12 answers as a 4.0 service, and a request with the header `OData-Version: 4.01` is rejected. Some 4.01 features work, but most of its shorter syntax doesn't, and several shortcuts don't fail: they quietly give the wrong result.

    | 4.01 shortcut | What TM1 does | Write instead |
    | --- | --- | --- |
    | `?select=Name` (no `$`) | Ignores the option and returns everything | `?$select=Name` |
    | `$filter=Type eq 'Numeric'` | Returns no rows | `$filter=Type eq 1` (see [Filtering on a type](#shaping-the-response)) |
    | `$SELECT`, `$Filter` | 400: option names are case-sensitive | `$select`, `$filter` |
    | `$filter=Name in ('Jan','Feb')` | 400 | `$filter=Name eq 'Jan' or Name eq 'Feb'` |
    | `/Cubes/Sales` | 400 | `/Cubes('Sales')` |
    | `"Dimensions@bind"`, `"@type"`, `{"@id": ...}` | 400 | Keep the `odata.` prefix: `"@odata.type"`, `{"@odata.id": ...}` |

    Two 4.01 features do work, and this book uses them:

    - **References in request bodies**: linking to an existing object with an object holding only `@odata.id`, such as `{"@odata.id": "Dimensions('Region')"}`. See [Create a cube](dimensions-and-cubes.md#create-a-cube).
    - **The JSON format** for [batch requests](async-and-batch.md#batch-requests).

## The URL

Every request goes to a URL with three parts:

```text
https://<your host>/.../api/v1/Databases('Sales')/Cubes('Sales')
\________________________________/\_______________/\____________/
          service root               database        resource
```

- The **service root** depends on how your database is hosted. Ask your administrator, or copy it from the connection details in Planning Analytics Workspace.
- The **database part** names the [database](../concepts/tm1-v12.md#servers-become-databases), here `Sales`.
- The **resource** is the object you want: a cube, a dimension, a process.

The examples in this chapter show only the resource part, starting with `/`. For example, `GET /Cubes` means `GET https://<your host>/.../api/v1/Databases('Sales')/Cubes`.

!!! note "v11 and v12"
    In v11 each server had its own port, and resource paths started straight after `/api/v1/`. In v12 a service hosts several databases, so paths include `Databases('<name>')`. The resource paths after that are the same as in v11.

## Signing in and sessions

How you authenticate depends on where your database runs. Planning Analytics as a Service uses API keys; Planning Analytics on IBM Software Hub uses the platform's own sign-in. See IBM's documentation for your platform.

After you sign in, the server starts a **session** and returns a session cookie, `TM1SessionId`. Send that cookie with each later request, so the server knows they belong to the same session. Most HTTP libraries do this for you if you reuse one client object, such as a `requests.Session` in Python.

| Action | Request |
| --- | --- |
| See your own session | `GET /ActiveSession` |
| See who you are signed in as | `GET /ActiveUser` or `GET /ActiveSession?$expand=User($select=Name)` |
| List all sessions (admin) | `GET /Sessions` |
| End your session | `POST /ActiveSession/tm1.Close` with body `{}` |

Close your session when a script finishes. Open sessions count against the server's resources until they time out.

## Naming objects in URLs

Objects are named in the URL by their key, which for most objects is the name, in single quotes:

```text
GET /Dimensions('Region')/Hierarchies('Region')/Elements('North')
```

Three rules catch people out:

1. **Encode special characters.** Spaces and characters such as `&`, `#` and `%` must be URL-encoded. `Sales Measure` becomes `Sales%20Measure`. Most HTTP libraries encode for you if you pass the path as a parameter rather than building the string by hand.
2. **Double single quotes.** A name containing `'` writes it twice: the element `Men's Bikes` becomes `Elements('Men''s Bikes')`. This is an OData rule.
3. **Names are not case-sensitive.** `Cubes('sales')` finds the cube `Sales`. TM1 has always matched names this way.

Some characters can't be used in object names at all. A name that contains a comma, semicolon or pipe (`|`) is rejected with 400 (`ObjectNameInvalid`), and so is a name that is blank or only a space (`ObjectNameIsBlank`).

## Shaping the response

OData query options control what comes back. They go after `?` in the URL, separated by `&`.

| Option | What it does | Example |
| --- | --- | --- |
| `$select` | Return only these properties | `GET /Cubes?$select=Name` |
| `$expand` | Include related objects in the same response | `GET /Cubes('Sales')?$expand=Dimensions($select=Name)` |
| `$filter` | Return only items that match | `GET /Dimensions('Product')/Hierarchies('Product')/Elements?$filter=Level eq 0` |
| `$orderby` | Sort the results | `GET /Processes?$orderby=Name` |
| `$top`, `$skip` | Return part of a long list | `GET /Dimensions?$top=10&$skip=20` |
| `$count` | Include the total number of items | `GET /Cubes?$count=true` |

For example, to list the dimensions of the Sales cube in order, with just their names:

```text
GET /Cubes('Sales')/Dimensions?$select=Name
```

```json
{
  "@odata.context": "../$metadata#Dimensions(Name)",
  "value": [
    { "Name": "Version" },
    { "Name": "Year" },
    { "Name": "Period" },
    { "Name": "Region" },
    { "Name": "Product" },
    { "Name": "Sales Measure" }
  ]
}
```

A collection always comes back in a `value` array. Properties starting with `@odata.` are OData annotations, which you can usually ignore.

!!! warning "Filtering on a type"
    Some properties, such as an element's `Type`, are **enumerations**: a fixed list of named values. In `$filter`, write them either as a number or with the type name in front. To find numeric elements, use `$filter=Type eq 1` or `$filter=Type eq tm1.ElementType'Numeric'` (element types are 1 Numeric, 2 String, 3 Consolidated).

    Don't write `Type eq 'Numeric'`. It isn't rejected: it quietly returns no elements, and `Type ne 'Consolidated'` quietly returns all of them.

!!! tip "Ask only for what you need"
    Without `$select`, TM1 returns every property. For large dimensions this makes responses much bigger and slower. Use `$select` in scripts as a habit.

### Model and control objects

Every database contains **control objects**, whose names start with `}` (see [Database objects](../concepts/database-objects.md)). To leave them out, use these functions instead of the plain collections:

| Request | Returns |
| --- | --- |
| `GET /ModelCubes()` | Cubes you created, without control cubes |
| `GET /ControlCubes()` | Only control cubes |
| `GET /ModelDimensions()` | Dimensions you created, without control dimensions |
| `GET /ControlDimensions()` | Only control dimensions |

## The metadata document

`GET /$metadata` returns a description of every object type, property and action the API offers. It is XML by default; add `?$format=json` for JSON.

You rarely read it by hand, but it is the most reliable reference for the exact names and types your database version supports. Tools that generate client code read it.

## Creating, changing and deleting

The HTTP method says what to do:

| Method | Meaning | Typical success code |
| --- | --- | --- |
| `GET` | Read | 200 OK |
| `POST` to a collection | Create | 201 Created |
| `POST` to an action (a name like `tm1.Execute`) | Do something | 200, 201 or 204 |
| `PATCH` | Change some properties | 200 OK or 204 No Content |
| `DELETE` | Delete | 204 No Content |

Actions are operations that don't fit create, read, update or delete, such as running a process. TM1's actions have names starting with `tm1.` when they act on an object, such as `POST /Processes('Load Sales')/tm1.ExecuteWithReturn`. Actions that act on the whole database, such as `POST /ExecuteMDX`, have no prefix.

Properties marked read-only in `$metadata`, such as `UniqueName`, are ignored if you send them.

## Errors

When a request fails, the response has an HTTP error status and a JSON body like this:

```json
{
  "error": {
    "code": "278",
    "message": "'Salse' can not be found in collection of type 'Cube'."
  }
}
```

Read the `message`: it is usually specific enough to tell you what went wrong. Some messages are short codes rather than sentences, such as `DimensionIsBeingUsedByCube` or `CubeCellWriteStatusRuleApplies`, but the words still say what the problem is.

| Status | Usual cause |
| --- | --- |
| 400 Bad Request | Invalid body, bad MDX syntax, an invalid name, missing security rights, or a TM1 rule broken (for example, deleting a dimension a cube still uses) |
| 401 Unauthorized | Not signed in, or the session has expired |
| 404 Not Found | The object doesn't exist, the name in the URL is misspelt or not encoded, or the path is wrong |
| 409 Conflict | For some object types, such as views, an object with that name already exists |

Status codes aren't fully consistent between object types: creating a duplicate view returns 409, but creating a duplicate dimension returns 400 ("A dimension named Region already exists."). Check the message rather than relying on the status code alone.

!!! warning "A 404 doesn't always mean a missing object"
    A request to a path that doesn't exist also returns 404. For example, `PATCH /Cubes('Sales')/Cells` returns 404 with "'Cells' resource can not be resolved on type 'Cube'", because cubes have no `Cells` path. If you get 404 for an object you know exists, check the rest of the path.

??? question "1. You want the names of all numeric elements in the Product dimension. Which request?"
    `GET /Dimensions('Product')/Hierarchies('Product')/Elements?$select=Name&$filter=Type eq 1`. Writing `Type eq 'Numeric'` would quietly return nothing.

??? question "2. Why might `GET /Cubes('Sales Plan')` fail when the cube exists?"
    The space isn't encoded. Send `Cubes('Sales%20Plan')`, or let your HTTP library encode the path.

??? question "3. How do you list your own cubes without the `}` control cubes?"
    `GET /ModelCubes()`.

!!! example "Try it"
    With your database from the [hands-on exercise](../concepts/exercise.md), send `GET /Cubes('Sales')/Dimensions?$select=Name` and check the dimensions come back in the order you created them.
