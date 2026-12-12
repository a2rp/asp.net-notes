# Chapter 017 - Understand HTTP Requests, Responses, and Status Codes

HTTP is the set of rules that lets a client and a web server exchange messages. A browser, mobile app, or another server sends a request. An ASP.NET Core application processes it and sends a response.

## The request and response cycle

A browser might ask for a page with `GET /products/42`. The server reads the method and path, runs matching middleware and endpoint code, and returns a status, headers, and possibly a body. The browser uses the response status and headers to decide what to display or how to process the body.

A simplified request looks like this:

~~~http
GET /products/42 HTTP/1.1
Host: shop.example.test
Accept: application/json
~~~

A simplified response could look like this:

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"name":"Notebook"}
~~~

The first line identifies the method and requested path in a request, or the status in a response. Headers provide extra information. A body is optional. A GET request usually has no body, while a POST request commonly carries data.

## Methods describe the intended action

- `GET` reads a resource. It should not change server data.
- `POST` submits data or asks the server to create/process something.
- `PUT` replaces a resource representation at a known address.
- `PATCH` changes selected fields.
- `DELETE` asks to remove a resource.
- `HEAD` asks for response headers without the response body.
- `OPTIONS` asks what communication options are available.

For an API with products, a useful mapping is `GET /api/products`, `GET /api/products/42`, `POST /api/products`, `PUT /api/products/42`, and `DELETE /api/products/42`. The actual behavior and authorization rules must be documented by the application.

A method is called safe when it is intended only to read data. GET is safe. A method is idempotent when repeating the same request has the same intended final effect as making it once. GET, PUT, and DELETE are generally idempotent by design. POST is generally not: submitting an order twice may create two orders. Network retries therefore need care.

## Status codes tell the result

Status codes are grouped by their first digit:

| Range | Meaning | Common examples |
| --- | --- | --- |
| 1xx | Informational | 100 Continue |
| 2xx | Request succeeded | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | Further navigation or caching action | 301 Moved Permanently, 304 Not Modified |
| 4xx | The request cannot be fulfilled as sent | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Content, 429 Too Many Requests |
| 5xx | The server failed while handling a seemingly valid request | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

Use a status that tells the client what happened. For example, after creating a product, `201 Created` is more informative than a generic `200 OK`. A successful DELETE may return `204 No Content` if there is no response body. A missing product should return `404 Not Found`. Invalid input should return a 4xx response, not pretend that the operation succeeded.

`401 Unauthorized` means the caller is not authenticated or has not provided acceptable credentials. `403 Forbidden` means the caller is known but is not allowed to perform this action. Despite its name, 401 is about authentication and 403 is about permission.

## Headers and bodies

Headers are name-value metadata. Common request headers include `Accept`, `Content-Type`, `Authorization`, and `If-None-Match`. Common response headers include `Content-Type`, `Cache-Control`, `Location`, and `ETag`.

`Accept` describes response formats the client can process. `Content-Type` describes the format of the body being sent. For example, a client can send `Content-Type: application/json` with a JSON POST body and `Accept: application/json` to request JSON in return.

Never treat a header or body as trusted simply because it came from a client. Validate input and check authorization on the server. Do not put passwords, private tokens, or other secrets in URLs because URLs can appear in logs and browser history.

## Read a request in ASP.NET Core

An ASP.NET Core endpoint can inspect request values and return an explicit result:

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/hello", (HttpRequest request) =>
{
    var name = request.Query["name"].ToString();
    if (string.IsNullOrWhiteSpace(name))
    {
        return Results.BadRequest(new { error = "A name is required." });
    }

    return Results.Ok(new { message = $"Hello, {name}!" });
});

app.Run();
~~~

A request to `/hello?name=Mina` receives a 200 response with JSON. A request to `/hello` receives a 400 response. Query values are untrusted input, so the example checks for a missing value before using it.

For a resource lookup, use a route value and a not-found response:

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();
var products = new Dictionary<int, string>
{
    [42] = "Notebook",
    [43] = "Pencil"
};

app.MapGet("/api/products/{id:int}", (int id) =>
    products.TryGetValue(id, out var name)
        ? Results.Ok(new { id, name })
        : Results.NotFound(new { error = "Product not found." }));

app.Run();
~~~

The `:int` route constraint rejects paths whose id segment is not an integer. An integer id that is not in the dictionary gets a 404 response. In a real application, data would normally come from a service or database.

## Create a resource response

For a created resource, return `201 Created` and provide a location that identifies the new resource. This makes the response easier for clients to use:

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();
var notes = new Dictionary<int, string>();
var nextId = 1;

app.MapPost("/api/notes", (CreateNote input) =>
{
    if (string.IsNullOrWhiteSpace(input.Text))
    {
        return Results.BadRequest(new { error = "Text is required." });
    }

    var id = nextId++;
    notes[id] = input.Text.Trim();
    var result = new { id, text = notes[id] };
    return Results.Created($"/api/notes/{id}", result);
});

app.MapGet("/api/notes/{id:int}", (int id) =>
    notes.TryGetValue(id, out var text)
        ? Results.Ok(new { id, text })
        : Results.NotFound());

app.Run();

record CreateNote(string Text);
~~~

`Results.Created` sets the response status to 201 and supplies a `Location` header. The in-memory dictionary is only for learning; its contents disappear when the process stops and it is not safe for concurrent production use.

## Observe a response

When an endpoint behaves unexpectedly, inspect the whole exchange:

1. Confirm the URL, method, and request body.
2. Check request headers such as `Content-Type` and `Accept`.
3. Read the status code before looking for a response body.
4. Inspect response headers, especially `Content-Type` and `Location`.
5. Check the response body for useful validation or error details.

A 404 and a 500 need different investigation. A 404 often means the route or resource was not found. A 500 means the server encountered an unhandled problem, which should be diagnosed with server-side logs rather than by exposing private exception details to clients.

## Exercises with answers

1. **A client fetches a product without changing it. Which method should it use?**
   Answer: `GET`.

2. **The server created a new order. Which status is more descriptive than a generic success?**
   Answer: `201 Created`, ideally with a `Location` header pointing to the order.

3. **The caller has no valid sign-in credentials. Is the usual response 401 or 403?**
   Answer: `401 Unauthorized`.

4. **A signed-in user tries to edit a resource they are not allowed to change. Is the usual response 401 or 403?**
   Answer: `403 Forbidden`.

5. **What is the difference between `Accept` and `Content-Type`?**
   Answer: `Accept` describes response formats the client can handle. `Content-Type` describes the format of the body currently being sent.

6. **Why might blindly retrying a POST create duplicate data?**
   Answer: POST is not generally idempotent. The server may process each submission as a new operation.

7. **A DELETE succeeds and there is no response body. Which status can represent this?**
   Answer: `204 No Content`.

## Solved coding challenge: build a tiny status-aware API

Create two endpoints. `GET /api/tasks/{id}` returns a task or 404. `POST /api/tasks` validates a title and creates a task with a 201 response and a `Location` header.

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();
var tasks = new Dictionary<int, TaskItem>();
var nextId = 1;

app.MapGet("/api/tasks/{id:int}", (int id) =>
    tasks.TryGetValue(id, out var task)
        ? Results.Ok(task)
        : Results.NotFound(new { error = "Task not found." }));

app.MapPost("/api/tasks", (CreateTask input) =>
{
    if (string.IsNullOrWhiteSpace(input.Title))
    {
        return Results.BadRequest(new { error = "Title is required." });
    }

    var task = new TaskItem(nextId++, input.Title.Trim(), false);
    tasks.Add(task.Id, task);
    return Results.Created($"/api/tasks/{task.Id}", task);
});

app.Run();

record CreateTask(string Title);
record TaskItem(int Id, string Title, bool IsComplete);
~~~

**Why this is a solution:** an invalid title gets 400, a successful creation gets 201 and a resource location, and a missing id gets 404. The status codes describe the outcome instead of returning the same status for every case.

## Chapter recap

- HTTP exchanges requests and responses between clients and servers.
- Methods express the intended action, while status codes summarize the result.
- Headers describe metadata and bodies carry optional data.
- Validate all client input and do not expose private server errors.
- Use clear statuses such as 201, 204, 400, 401, 403, and 404 where they fit.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
