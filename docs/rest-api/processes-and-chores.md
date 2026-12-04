# Processes and chores

A **process** is a TurboIntegrator (TI) script stored in the database. A **chore** runs one or more processes in order, on demand or on a schedule. This page shows how to create, run and check both over the REST API.

For what TI code can do, see the [TurboIntegrator](../turbointegrator/index.md) chapter. This page is about managing and running processes from outside.

## The process object

A process has a name, optional parameters, and up to four blocks of code, run in this order:

| Property | What it holds |
| --- | --- |
| `Name` | The process name |
| `Parameters` | Values the caller can pass in, each with `Name`, `Prompt`, `Value` (the default) and `Type` (`Numeric` or `String`) |
| `PrologProcedure` | Code run once at the start |
| `MetadataProcedure` | Code run once per data source record, for changing dimensions |
| `DataProcedure` | Code run once per data source record, for changing data |
| `EpilogProcedure` | Code run once at the end |
| `DataSource` | Where records come from, if anywhere. Its `Type` is `None` for a process with no data source. |

## Create a process

This process sets the Budget Units for one region and product, using two parameters:

```text
POST /Processes
```

```json
{
  "Name": "Set Budget Units",
  "Parameters": [
    { "Name": "pRegion", "Prompt": "Region", "Value": "North", "Type": "String" },
    { "Name": "pUnits", "Prompt": "Units", "Value": 0, "Type": "Numeric" }
  ],
  "PrologProcedure": "CellPutN(pUnits, 'Sales', 'Budget', '2026', 'Jan', pRegion, 'Bikes', 'Units');",
  "DataSource": { "Type": "None" }
}
```

The server returns **201 Created**. Each block of code is one JSON string; write line breaks as `\n`.

To change a process later, `PATCH /Processes('Set Budget Units')` with just the properties you want to change. To delete it, `DELETE /Processes('Set Budget Units')`.

!!! note "Saving doesn't check the code"
    A process with errors in its code can still be saved, and the errors only show up when it runs. To check the code without running it, compile it:

    ```text
    POST /Processes('Set Budget Units')/tm1.Compile
    ```

    The response lists any syntax errors, with the procedure, line number and message, for example `{"Procedure": "Prolog", "LineNumber": 1, "Message": "Syntax error on or before: ..."}`. An empty list means the code compiles.

## Run a process

Use `tm1.ExecuteWithReturn`, passing the parameter values you want to override:

```text
POST /Processes('Set Budget Units')/tm1.ExecuteWithReturn
```

```json
{
  "Parameters": [
    { "Name": "pRegion", "Value": "South" },
    { "Name": "pUnits", "Value": 25 }
  ]
}
```

The request waits until the process finishes, then returns the result:

```json
{
  "ProcessExecuteStatusCode": "CompletedSuccessfully"
}
```

Parameters you leave out use their default `Value`. To run with all defaults, send `{}`.

!!! warning "Misspelt parameter names are ignored"
    If a parameter `Name` in the request doesn't match one of the process's parameters, TM1 ignores it without an error and uses the default instead. Sending `pRgn` instead of `pRegion` above would quietly write to North.

!!! warning "Check the status, not just the HTTP code"
    A process that fails still produces a successful HTTP response, because the request to *run* it worked. Always check `ProcessExecuteStatusCode`.

| `ProcessExecuteStatusCode` | Meaning |
| --- | --- |
| `CompletedSuccessfully` | Finished with no errors |
| `CompletedWithMessages` | Finished, and wrote messages to the error log |
| `HasMinorErrors` | Finished, but some statements failed. The changes that worked are kept. Check the error log. |
| `QuitCalled` | The code called `ProcessQuit` |
| `RollbackCalled` | The code called `ProcessRollback`; its changes were undone |
| `Aborted` | Stopped by an error, such as a syntax error or a call to `ProcessError`. Its changes were undone. |

For example, a process that writes one cell and then writes to an element that doesn't exist finishes with `HasMinorErrors`, and the first write is kept. A process that writes a cell and then calls `ProcessError` finishes with `Aborted`, and the write is undone.

### Reading the error log

When a run has errors, the server writes an error log file. To find out which one, add `?$expand=ErrorLogFile` to the run request:

```text
POST /Processes('Set Budget Units')/tm1.ExecuteWithReturn?$expand=ErrorLogFile
```

If there were errors, the response includes an `ErrorLogFile` object whose `Filename` names the log:

```json
{
  "ProcessExecuteStatusCode": "HasMinorErrors",
  "ErrorLogFile": { "Filename": "ProcessLog_20260115093000_..._Set Budget Units.jsonl" }
}
```

Read its text with:

```text
GET /ErrorLogFiles('<Filename>')/Content
```

The log has one JSON object per line, each with a `level` (such as `info` or `error`) and a `message` that gives the procedure and line number of each error. `GET /ErrorLogFiles?$select=Filename` lists all the logs.

!!! note "v11 and v12"
    In v11, error log files were written to the server's log folder on disk. In v12 there is no folder you can browse, so you read error logs through the API (or Planning Analytics Workspace).

### The older `tm1.Execute` action

`POST /Processes('<name>')/tm1.Execute` also runs a process, but returns only **204 No Content**, with no status. Prefer `tm1.ExecuteWithReturn` so your code can tell whether the process worked.

### Running code without saving a process

You can also run TI code without saving it as a process first, by sending the process definition in the body of the database-level `ExecuteProcessWithReturn` action:

```text
POST /ExecuteProcessWithReturn
```

```json
{
  "Process": {
    "PrologProcedure": "CellPutN(0, 'Sales', 'Budget', '2026', 'Jan', 'North', 'Bikes', 'Units');"
  }
}
```

This is useful for one-off fixes and for scripts that generate code. The response has the same shape as for a saved process.

## Long-running processes

A request to `tm1.ExecuteWithReturn` stays open until the process finishes. For a process that takes minutes, that can hit a timeout in your HTTP client or a proxy. Run it **asynchronously** instead, and check back later. See [Asynchronous requests and jobs](async-and-batch.md#asynchronous-requests).

## Chores

A chore runs a list of processes, called **tasks**, in order. It can run on a schedule or when you ask.

### Create a chore

This chore runs two processes every night at 02:00 UTC:

```text
POST /Chores
```

```json
{
  "Name": "Nightly Load",
  "StartTime": "2026-01-01T02:00:00Z",
  "DSTSensitive": false,
  "Active": false,
  "ExecutionMode": "MultipleCommit",
  "Frequency": "P1DT00H00M00S",
  "Tasks": [
    {
      "Step": 0,
      "Process": { "@odata.id": "Processes('Load Actuals')" },
      "Parameters": [ { "Name": "pYear", "Value": "2026" } ]
    },
    {
      "Step": 1,
      "Process": { "@odata.id": "Processes('Set Budget Units')" },
      "Parameters": [
        { "Name": "pRegion", "Value": "West" },
        { "Name": "pUnits", "Value": 4 }
      ]
    }
  ]
}
```

| Property | Meaning |
| --- | --- |
| `StartTime` | When the schedule starts, as a date and time with a time-zone offset. `Z` means UTC. When you read the chore back, the server may show the same moment in its own time zone, for example `2026-01-01T07:30:00+05:30` for 02:00 UTC. |
| `DSTSensitive` | Whether the run time moves with daylight saving time |
| `Frequency` | Time between runs, as an ISO 8601 duration: `P1DT00H00M00S` is daily, `P0DT01H00M00S` hourly |
| `ExecutionMode` | `SingleCommit`: all tasks' changes are saved together at the end. `MultipleCommit`: each task's changes are saved as it finishes. |
| `Active` | Whether the schedule is switched on |
| `Tasks` | The processes to run, in `Step` order, with their parameter values |

Each task links to an existing process with a **reference**, `{"@odata.id": "Processes('<name>')"}` (the older form `"Process@odata.bind": "Processes('<name>')"` also works). The processes must exist before you create the chore; a task naming a missing process returns 404.

!!! warning "Give every parameter a value"
    A task must list a value for **every** parameter of its process. Unlike running a process directly, defaults aren't filled in: a task that leaves one out is rejected with 400 "Mismatch between task parameter count and process parameter count".

### Run and schedule a chore

| Task | Request |
| --- | --- |
| Switch the schedule on | `PATCH /Chores('Nightly Load')` with `{"Active": true}` |
| Switch it off | `PATCH /Chores('Nightly Load')` with `{"Active": false}` |
| Run it now | `POST /Chores('Nightly Load')/tm1.Execute` with `{}` |
| See its tasks | `GET /Chores('Nightly Load')/Tasks?$expand=Process($select=Name)` |
| Delete it | `DELETE /Chores('Nightly Load')` |

Running a chore on demand works whether or not its schedule is active.

`tm1.Execute` on a chore returns **204 No Content** when it finishes, without a status. To check the outcome, look at the data the chore's processes were meant to change, or at the error logs.

!!! tip "SingleCommit or MultipleCommit?"
    With `SingleCommit`, if a later task fails, the changes from the earlier tasks are undone as well, so the chore is all or nothing. With `MultipleCommit`, earlier tasks keep their changes. Choose `SingleCommit` when the tasks only make sense together.

## Gotchas

| Symptom | Cause |
| --- | --- |
| HTTP 201 but nothing changed | The process failed. Check `ProcessExecuteStatusCode` and the error log. |
| Process saved fine but aborts at once | The code has a syntax error. Run `tm1.Compile` to see it. |
| Run request times out | The process takes longer than your client waits. Run it [asynchronously](async-and-batch.md#asynchronous-requests). |
| 404 when creating a chore | A task names a process that doesn't exist. |
| 400 "Mismatch between task parameter count..." | A task doesn't give a value for every parameter of its process. |
| A chore never runs | `Active` is false, or `StartTime` is in the future. |
| Parameter value ignored, default used | The parameter `Name` in the request doesn't match the process's parameter name. TM1 doesn't report this. |

??? question "1. A run returns HTTP 201. Did the process succeed?"
    Not necessarily. The HTTP code says the run request worked. Check `ProcessExecuteStatusCode` for `CompletedSuccessfully`.

??? question "2. Where do you find the details of a failed run in v12?"
    In the error log file named by `ErrorLogFile` (add `$expand=ErrorLogFile` to the run request). Read it with `GET /ErrorLogFiles('<Filename>')/Content`.

??? question "3. A chore has three tasks and the third fails. With `SingleCommit`, what happens to the changes from the first two?"
    They are undone too. `SingleCommit` saves all tasks' changes together, or none of them.

!!! example "Try it"
    Create the `Set Budget Units` process above, run it with `pRegion` = `South` and `pUnits` = `25`, and check the status. Then read the cell back with the MDX from [Reading and writing cells](reading-and-writing-cells.md#reading-with-mdx), with Budget in the `WHERE` clause.
