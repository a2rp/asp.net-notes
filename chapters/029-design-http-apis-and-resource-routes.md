# Chapter 029 - Design HTTP APIs and Resource Routes

An HTTP API lets one program request data or actions from another over HTTP. A useful API has clear resource names, predictable methods, meaningful status codes, and stable request and response shapes. Good API design helps client developers understand what to send and what to expect.

## Model resources as nouns

A resource is something the API can identify and represent, such as a book, task, profile, or order. Use nouns in collection paths:

- `GET /api/books` lists books.
- `GET /api/books/42` reads one book.
- `POST /api/books` creates a book.
- `PUT /api/books/42` replaces a book.
- `PATCH /api/books/42` changes selected fields.
- `DELETE /api/books/42` removes a book.

Avoid paths that encode the HTTP method in the name, such as `/api/getBooks` or `/api/deleteBook/42`. HTTP methods already express the intended action. Some operations do not map neatly to a resource update. In those cases, design a clear subresource or command endpoint and explain its behavior.

Use plural collection names consistently. Route spelling and casing should be consistent across the API. Use route parameters to identify one resource and query parameters for optional selection, filtering, pagination, or sorting.

## Use methods consistently

A method tells the client the kind of operation requested:

- `GET` retrieves data and should not change state.
- `POST` submits data, creates a resource, or performs a non-idempotent operation.
- `PUT` replaces the representation at a known resource URI.
- `PATCH` applies selected changes according to a defined patch format.
- `DELETE` removes a resource.

A request can be retried by a client or intermediary after a network failure. Design idempotent operations so repeating them has a predictable effect. A repeated `PUT` that replaces the same representation should leave the resource in the same state. A repeated `POST` may create duplicates unless the API uses an idempotency key or another duplicate-prevention strategy.

Use a request DTO rather than exposing a database entity as the API contract. The input type should include only client-controlled fields. The output type should include only data the client is allowed to see.

## Return suitable status codes

Choose the status based on the result:

- `200 OK` when a request succeeded and includes a response body.
- `201 Created` when a resource was created, ideally with a `Location` header.
- `202 Accepted` when work was accepted for later processing.
- `204 No Content` when the request succeeded and has no response body.
- `400 Bad Request` for malformed or invalid input.
- `401 Unauthorized` when valid authentication is missing.
- `403 Forbidden` when the authenticated caller lacks permission.
- `404 Not Found` when the resource is not available at that address.
- `409 Conflict` when the operation conflicts with the current state.
- `429 Too Many Requests` when the client exceeded a rate limit.
- `5xx` for server-side failures.

Do not return 200 with a body like `{ "error": "not found" }` for every outcome. The status code is part of the API contract and lets clients make decisions consistently.

## Design request and response shapes

A create request might look like:

~~~json
{
  "title": "API Design Basics",
  "author": "Ravi Shah"
}
~~~

A response can include server-generated values:

~~~json
{
  "id": 42,
  "title": "API Design Basics",
  "author": "Ravi Shah",
  "createdAt": "2026-12-09T10:30:00Z"
}
~~~

The server owns the generated id and timestamp. Do not accept those values from a client unless there is a deliberate import or synchronization use case. Define nullability, formats, and limits. Keep property names and response structures consistent.

A successful create endpoint might return:

~~~csharp
app.MapPost("/api/books", (CreateBookRequest input) =>
{
    var id = 42;
    var response = new BookResponse(id, input.Title, input.Author);
    return Results.Created($"/api/books/{id}", response);
});

record CreateBookRequest(string Title, string Author);
record BookResponse(int Id, string Title, string Author);
~~~

In a real application, validate `input`, save it through a service, and use the saved identifier. Do not return sample data as if it were persisted.

## Use query parameters for collection operations

Collection endpoints often need filters and paging:

~~~http
GET /api/books?author=Ravi&page=2&pageSize=20
~~~

Query parameters are appropriate for optional selection criteria. Validate them and apply reasonable bounds. For example, default `pageSize` to a small value and cap it to prevent one request from asking for an unbounded response.

Use a stable sorting rule for pagination. If many records can change while clients page through them, cursor-based pagination may be more reliable than offset-based paging. The API should state how filters, sorting, and page tokens work.

## Design nested routes carefully

A route such as `/api/books/42/reviews` expresses a relationship between a book and its reviews. Nested routes are useful when a child resource only makes sense within its parent. Avoid deeply nesting every relationship, because long routes become difficult to use and resources may need their own collection endpoints.

If a review has its own identity and lifecycle, it can also have `/api/reviews/9`. Use the form that best represents the resource and authorization boundary. Check that the parent exists and that the caller can access it.

## Plan for API changes

An API contract includes routes, methods, statuses, headers, and JSON shapes. Changing a response field or route can break existing clients. Prefer adding optional fields and new capabilities in compatible ways. Remove or rename fields only with a migration plan and a clear versioning strategy.

Do not create a new version for every tiny internal implementation change. Version when the public contract must change incompatibly, and communicate support periods to clients. The exact versioning mechanism should be chosen consistently for the API.

## Make errors consistent

Return the same general error format across related endpoints. A validation response should identify invalid fields. A missing resource should have the appropriate status. Error text should be safe and useful, while internal stack traces remain in server logs.

Avoid exposing whether a sensitive record exists when that information itself should remain private. Security and authorization rules can affect whether to return 403 or a generic 404. Apply the application's policy consistently.

## Exercises with answers

1. **Which path is clearer for reading one book: `/api/getBook/42` or `/api/books/42`?**
   Answer: `/api/books/42`; the HTTP method communicates the operation.

2. **Which method should retrieve a collection without modifying it?**
   Answer: `GET`.

3. **What header is useful after a successful creation?**
   Answer: `Location`, pointing to the created resource.

4. **Why should clients not usually choose a new resource's id?**
   Answer: The server owns identity generation and must prevent collisions or unauthorized assignment.

5. **Where should optional filters and paging values normally go?**
   Answer: Query parameters on the collection route.

6. **What is the difference between 401 and 403?**
   Answer: 401 means authentication is missing or unacceptable. 403 means the caller is authenticated but not permitted.

7. **Why can a repeated POST be risky?**
   Answer: It may create the same resource or operation more than once if the client retries.

## Solved coding challenge: design a notes API

Design endpoints for notes with `id`, `title`, and `body`. Support listing, reading, creation, and deletion. Return 201 for creation and 404 for a missing note.

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();
var notes = new Dictionary<int, NoteResponse>();
var nextId = 1;

app.MapGet("/api/notes", () => Results.Ok(notes.Values));

app.MapGet("/api/notes/{id:int}", (int id) =>
    notes.TryGetValue(id, out var note)
        ? Results.Ok(note)
        : Results.NotFound());

app.MapPost("/api/notes", (CreateNoteRequest input) =>
{
    if (string.IsNullOrWhiteSpace(input.Title) || string.IsNullOrWhiteSpace(input.Body))
    {
        return Results.BadRequest(new { error = "Title and body are required." });
    }

    var id = nextId++;
    var note = new NoteResponse(id, input.Title.Trim(), input.Body.Trim());
    notes[id] = note;
    return Results.Created($"/api/notes/{id}", note);
});

app.MapDelete("/api/notes/{id:int}", (int id) =>
    notes.Remove(id) ? Results.NoContent() : Results.NotFound());

app.Run();

record CreateNoteRequest(string Title, string Body);
record NoteResponse(int Id, string Title, string Body);
~~~

**Why this is a solution:** the collection uses a plural noun, each method has a clear purpose, creation returns 201 with a location, deletion returns 204 after success, and missing ids return 404. A production version should use durable storage and concurrency-safe access.

## Chapter recap

- Design routes around resources and let HTTP methods express actions.
- Use status codes that accurately describe the outcome.
- Keep request and response DTOs separate from database entities.
- Validate filters and page sizes, and document stable response shapes.
- Make compatibility and error consistency part of the API contract.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
