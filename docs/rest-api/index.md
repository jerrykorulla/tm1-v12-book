# REST API

In TM1 v12 the REST API is the only way to talk to a database. Planning Analytics Workspace, Planning Analytics for Microsoft Excel, Cubewise Arc and your own scripts all use it. See [What's new in TM1 v12](../concepts/tm1-v12.md#the-rest-api-is-the-only-interface).

This chapter shows how to use the API directly: to build models, read and write data, and run processes from your own code. The examples use the [sample model](../concepts/index.md#the-sample-model), so you can try them against the database you built in the [hands-on exercise](../concepts/exercise.md).

## In this chapter

Read the pages in order if you are new to the API. Start with **REST API basics**, because the other pages assume it.

| Page | What you will learn |
| --- | --- |
| [REST API basics](basics.md) | URLs, sessions, OData query options such as `$select` and `$filter`, naming rules and errors |
| [Dimensions and cubes](dimensions-and-cubes.md) | Creating and changing dimensions, hierarchies, elements, attributes, cubes and rules |
| [Reading and writing cells](reading-and-writing-cells.md) | Running MDX and views, reading cellsets, and writing values |
| [Processes and chores](processes-and-chores.md) | Creating and running TurboIntegrator processes and chores, and checking the result |
| [Asynchronous requests, jobs and batches](async-and-batch.md) | Running long requests in the background, watching and cancelling jobs, and sending many requests at once |
| [Sandboxes](sandboxes.md) | Creating, using, publishing and deleting sandboxes over REST and from TurboIntegrator, and how the sandbox dimension affects cellsets |

## What you need

- A TM1 v12 database you can change. Use a development database, never production.
- A way to send HTTP requests: a tool such as Postman or curl, or a programming language with an HTTP library.
- The database's URL and a way to sign in. See [Signing in and sessions](basics.md#signing-in-and-sessions).

!!! tip "Libraries"
    For Python, the open-source **TM1py** library wraps the REST API in Python functions, so you don't have to build requests by hand. Knowing the underlying requests in this chapter still helps when something goes wrong.

## IBM's reference

This chapter teaches the parts of the API you use most. For the full list of objects, properties and actions, see the *TM1 REST API* reference in IBM's Planning Analytics documentation, or read your database's own description at `GET /$metadata` (see [The metadata document](basics.md#the-metadata-document)).
