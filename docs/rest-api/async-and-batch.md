# Asynchronous requests, jobs and batches

Most REST requests finish in well under a second. This page covers the tools for the ones that don't, and for when you need to send many requests at once:

- **Asynchronous requests** let a long-running request continue on the server while your client gets on with other work.
- **Jobs** show what is running on the database and let you cancel it.
- **Batch requests** send many requests in one HTTP call.

## Asynchronous requests

Normally a request stays open until the server has finished: a process that runs for ten minutes keeps your HTTP connection open for ten minutes. Many HTTP clients, proxies and load balancers give up long before that.

To avoid this, add the header **`Prefer: respond-async`** to the request:

```text
POST /Processes('Load Actuals')/tm1.ExecuteWithReturn
Prefer: respond-async
```

```json
{}
```

Instead of waiting, the server answers straight away with **202 Accepted** and a `Location` header. The `Location` is the address of the result, which will exist once the work is done.

!!! warning "The `Location` is relative"
    The `Location` header is a **relative** URL, such as `../_async('b851a41a-...')`. Resolve it against the URL of the request you sent, the way a browser resolves a relative link. For a request to `.../Databases('Sales')/Processes('Load Actuals')/tm1.ExecuteWithReturn`, it resolves to `.../Databases('Sales')/_async('b851a41a-...')`. In Python, `urllib.parse.urljoin(request_url, location)` does this.

### Getting the result

Send a `GET` to the `Location` URL:

- While the work is still running, you get **202** again, with an empty body. Wait a few seconds and try again.
- When it has finished, you get **200** and the response the original request would have returned, such as the process status. A response header, **`Asyncresult`**, holds the original request's HTTP status, for example `201`.

| `Asyncresult` | Meaning |
| --- | --- |
| `200`, `201` or `204` | The request finished |
| `500` | The request failed. The body has the error; a cancelled job gives "Operation has been canceled." |

`Asyncresult` describes the *request*, not the work it started. A process that aborts still gives `Asyncresult: 201`, because running it worked. Always check the result body as well: for a process, that means checking `ProcessExecuteStatusCode` (see [Run a process](processes-and-chores.md#run-a-process)).

### Waiting a little first

`Prefer: respond-async, wait=10` tells the server to wait up to 10 seconds. If the work finishes in that time, you get the normal response straight away. If not, you get 202 and a `Location` as above. This suits requests that are usually quick but sometimes slow.

### Cancelling

To cancel asynchronous work before it finishes, send `DELETE` to its `Location` URL. The server returns **204 No Content** and stops the work. The `Location` then returns 404, because there is no longer a result to collect.

### What can run asynchronously

`Prefer: respond-async` is most useful for:

| Request | Why |
| --- | --- |
| `POST /Processes('<name>')/tm1.ExecuteWithReturn` | Processes can run for minutes or hours |
| `POST /ExecuteMDX` and `POST /Cubes('<cube>')/Views('<view>')/tm1.Execute` | Large queries on big cubes |
| `POST /$batch` | A batch of many requests |

## Jobs

A **job** is a piece of work running on the database: a request being handled, a process, a chore. `GET /Jobs` lists them:

```text
GET /Jobs?$select=ID,Description,State,ElapsedTime,WaitTime&$count=true
```

```json
{
  "@odata.count": 1,
  "value": [
    {
      "ID": "3a9e0c12-example",
      "Description": "POST /Processes('Load Actuals')/tm1.ExecuteWithReturn",
      "State": "Running",
      "ElapsedTime": "P0DT00H02M10S",
      "WaitTime": "P0DT00H00M00S"
    }
  ]
}
```

| Property | Meaning |
| --- | --- |
| `ID` | The job's identifier, used to cancel it |
| `Description` | The request the job is running, such as `POST /Processes('Load Actuals')/tm1.ExecuteWithReturn`, or `RunProcess <name>` for a process started in the background by another process |
| `State` | `Running`, or `Waiting` if it is waiting for another job to finish |
| `ElapsedTime` | How long the job has been running, as an ISO 8601 duration |
| `WaitTime` | How long it has spent waiting |

To find a particular job, filter on its description:

```text
GET /Jobs?$filter=contains(Description,'Load Actuals')
```

### Cancelling a job

```text
POST /Jobs('<id>')/tm1.Cancel
```

```json
{}
```

The server returns **204 No Content** and stops the job. If the job was started asynchronously, its `Location` then returns `Asyncresult: 500` with the message "Operation has been canceled."

If a process started other processes in the background (with the TI function `RunProcess`), each appears as its own job:

- **Cancelling the parent** cancels the processes it started as well.
- **Cancelling one of the started processes** cancels only that one. The parent and the others keep running.

!!! note "v11 and v12"
    v11 had no `Jobs` collection; you looked at running **threads** instead. `Jobs` was added during the v12 releases, so a database on an early v12 release may not have it. Check `$metadata` if `GET /Jobs` returns 404.

## Batch requests

A **batch request** packs several requests into one HTTP call. It saves the time of a round trip for each request, which matters when you have hundreds of small requests or a slow network.

Send the batch to `$batch` with a JSON body listing the requests:

```text
POST /$batch
```

```json
{
  "requests": [
    { "id": "cubes", "method": "GET", "url": "ModelCubes()?$select=Name" },
    { "id": "dims", "method": "GET", "url": "ModelDimensions()?$select=Name" }
  ]
}
```

Each request has:

| Field | Meaning |
| --- | --- |
| `id` | Your name for the request, as a **string**. It must be unique in the batch. |
| `method` | `GET`, `POST`, `PATCH` or `DELETE` |
| `url` | The resource path, relative to the database, with no leading `/`. A leading `/` returns 400 ("cannot use a different service root"). |
| `headers` | Optional headers, for example `{"content-type": "application/json"}` |
| `body` | Optional JSON body |
| `dependsOn` | Optional list of `id`s that must finish first |

The response lists one result per request, with the same `id`s:

```json
{
  "responses": [
    { "id": "cubes", "status": 200, "body": { "value": [ { "Name": "Sales" } ] } },
    { "id": "dims", "status": 200, "body": { "value": [ { "Name": "Version" }, ... ] } }
  ]
}
```

!!! warning "Check every status"
    The batch itself returns **200** even if some of the requests in it failed. Check the `status` of each item in `responses`.

### Ordering with `dependsOn`

Requests without `dependsOn` may run **in parallel**, in any order. When one request needs another to finish first, list it in `dependsOn`.

You can also start a `url` with `$` and another request's `id`. It is replaced by the location of the object that request created. This batch creates a dimension, then reads it back:

```json
{
  "requests": [
    {
      "id": "create",
      "method": "POST",
      "url": "Dimensions",
      "headers": { "content-type": "application/json" },
      "body": {
        "Name": "Channel",
        "Hierarchies": [ { "Name": "Channel", "Elements": [ { "Name": "Retail" }, { "Name": "Online" } ] } ]
      }
    },
    {
      "id": "read",
      "method": "GET",
      "url": "$create/Hierarchies('Channel')/Elements?$select=Name",
      "dependsOn": ["create"]
    }
  ]
}
```

`$create` becomes `Dimensions('Channel')`, so the second request reads the new dimension's elements. The `$id` must be at the start of the URL: `Cubes/$x` gives that request a 400 ("Resource ... is invalid").

### When a request fails

If a request fails, every request that depends on it is skipped and gets status **424 Failed Dependency**. Requests that don't depend on the failed one still run.

| Request | `dependsOn` | Result if `b` returns 404 |
| --- | --- | --- |
| `a` | | Runs |
| `b` | `a` | 404 |
| `c` | `b` | Skipped, 424 |
| `d` | `a` | Runs |

### Batch rules

- Request `id`s must be strings. A number such as `"id": 1` returns 400.
- `dependsOn` must be a list, even for one id: `["create"]`, not `"create"`.
- You can't put a batch inside a batch.
- All requests in a batch must go to the same database.
- Add `Prefer: respond-async` to the batch request to run the whole batch [asynchronously](#asynchronous-requests). The result at the `Location` is the usual `responses` list.

## Gotchas

| Symptom | Cause |
| --- | --- |
| Long requests fail with a gateway or timeout error | A proxy or client gave up. Use `Prefer: respond-async`. |
| Polling the `Location` keeps returning 202 | The work is still running. Check `GET /Jobs` to see it. |
| Polling the `Location` returns 404 | The URL wasn't resolved relative to the original request, or the work was cancelled with `DELETE`. |
| A background process keeps running after you cancel another | Cancelling a started process doesn't cancel its parent or siblings. Cancel the parent job instead. |
| Batch returns 200 but nothing happened | One of the requests failed. Check each `status` in `responses`. |
| Batch request returns 424 | A request it depends on failed. |
| Batch returns 400 straight away | An `id` is a number, `dependsOn` isn't a list, or the batch is nested. |

??? question "1. You send a process run with `Prefer: respond-async`. What tells you whether the process worked?"
    Poll the `Location` until you get 200. The `Asyncresult` header says whether the request itself succeeded, and the body's `ProcessExecuteStatusCode` says whether the process did. A process that aborts still gives `Asyncresult: 201`.

??? question "2. In a batch, request `c` depends on `b`, and `b` fails. What does `c` return?"
    424 Failed Dependency. It isn't run.

??? question "3. How do you stop a process that is taking too long?"
    Find its job with `GET /Jobs`, then `POST /Jobs('<id>')/tm1.Cancel`. If you started it asynchronously, you can also `DELETE` its `Location` URL.

!!! example "Try it"
    Create a process whose Prolog is `Sleep(30000);` (it waits 30 seconds). Run it with `Prefer: respond-async`, list `GET /Jobs` while it runs, then poll the `Location` until it finishes.
