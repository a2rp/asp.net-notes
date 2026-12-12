# Chapter 015 - Route Requests to Endpoints

## What is routing?

Routing connects an incoming HTTP request to application code. ASP.NET Core compares details such as the path and HTTP method with the routes you registered.

A route may contain fixed text and parameters:

~~~text
/api/products
/api/products/42
/api/products/42/reviews
~~~

The first path may list products, the second may identify one product, and the third may identify its reviews. Use clear, consistent paths so clients can predict how to call the application.

## Map routes by HTTP method

Minimal APIs use methods such as `MapGet`, `MapPost`, `MapPut`, `MapPatch`, and `MapDelete`:

~~~csharp
var app = WebApplication.Create();

app.MapGet("/api/products", () => new[] { "Mug", "Notebook" });
app.MapGet("/api/health", () => Results.Ok(new { State = "Ready" }));

app.Run();
~~~

A GET route reads data. A POST route commonly creates a resource or runs an operation. Use a method that matches the intended behavior.

## Read route parameters

A route parameter is a value captured from a part of the path:

~~~csharp
app.MapGet("/api/products/{id}", (string id) =>
    Results.Ok(new { ProductId = id }));
~~~

Constrain the value to a type when possible:

~~~csharp
app.MapGet("/api/products/{id:int}", (int id) =>
    Results.Ok(new { ProductId = id }));
~~~

The `int` constraint means a non-integer path does not match this endpoint. A real database-backed endpoint should also check whether that integer identifies an existing product.

Common route constraints include integer, boolean, GUID, and length or range constraints. Use a constraint to narrow matching, not to replace application validation.

## Read query parameters

Query parameters usually filter or control a collection request:

~~~text
/api/products?search=mug&page=2
~~~

Minimal API handler parameters can be bound from the query string:

~~~csharp
app.MapGet("/api/products", (string? search, int page = 1) =>
{
    if (page < 1)
    {
        return Results.BadRequest(new { Error = "Page must be at least 1." });
    }

    return Results.Ok(new { Search = search, Page = page });
});
~~~

Route parameters identify a resource. Query parameters commonly filter, sort, or paginate a collection. A request body is commonly used to submit a larger structured value.

## Group related endpoints

A route group can apply a shared path prefix and shared endpoint configuration:

~~~csharp
var products = app.MapGroup("/api/products");

products.MapGet("/", () => new[] { "Mug", "Notebook" });
products.MapGet("/{id:int}", (int id) =>
    Results.Ok(new { Id = id, Name = "Example product" }));
~~~

The full paths are `/api/products/` and `/api/products/{id}`. Groups help keep route registration organized. They can also apply common authorization or metadata later.

## Route matching and status codes

A route path and an HTTP method both matter. If a path exists for POST but the client sends GET, the result may be 405 Method Not Allowed. If no endpoint matches the requested path and method, the result is usually 404 Not Found.

A route constraint can also make a path fail to match. For example, `/api/products/abc` does not match a route constrained to an integer ID. The framework does not know whether the product exists; your application or data service checks that separately.

Use explicit results to communicate outcomes:

~~~csharp
app.MapGet("/api/products/{id:int}", (int id) =>
{
    if (id == 42)
    {
        return Results.Ok(new { Id = id, Name = "Blue mug" });
    }

    return Results.NotFound();
});
~~~

This is a small example with one known ID. A real app would query a repository or database.

## Name endpoints when generating links

An endpoint can be given a name for link generation:

~~~csharp
app.MapGet("/api/products/{id:int}", (int id) =>
    Results.Ok(new { Id = id }))
    .WithName("GetProductById");
~~~

Names help application code create links without duplicating path templates. Keep names unique within the app.

## Route values, query values, and body values

Consider a product search request:

- `/api/products/42`: route value `id` identifies a product.
- `/api/products?category=books`: query value filters a collection.
- POST body `{ "name": "A5 notebook", "price": 3.25 }`: body carries a structured creation request.

Choose the location that makes the request clear. Avoid placing large or sensitive payloads in a URL, because URLs may appear in logs and browser history.

## Exercises with answers

### 1. What does routing do?

**Answer:** It matches the incoming request, including its path and method, to a registered endpoint.

### 2. When is a route parameter useful?

**Answer:** It is useful when a path identifies a particular resource, such as `/api/products/42`.

### 3. When are query parameters commonly used?

**Answer:** They commonly filter, sort, or paginate a collection, such as products matching a search term.

### 4. What does `{id:int}` do?

**Answer:** It constrains the route parameter to an integer-shaped value. It does not prove that a matching record exists.

### 5. What status code commonly indicates that a route exists for a different HTTP method?

**Answer:** 405 Method Not Allowed.

### 6. What status code should a data-backed endpoint return when a well-formed ID has no matching record?

**Answer:** 404 Not Found.

### 7. Should an API put a large request object in a URL query string?

**Answer:** Usually not. Use a request body for structured data, and avoid putting sensitive values in URLs.

## Coding challenge: Build a small book route group

Create a group under `/api/books`. Add a GET route that accepts an optional `search` query parameter and returns matching titles from an in-memory list. Add another route that returns a book by integer ID or 404 when it is missing.

### Solution

~~~csharp
var app = WebApplication.Create();

var books = new List<Book>
{
    new(1, "River Atlas"),
    new(2, "Small Systems"),
    new(3, "Garden Notes")
};

var routes = app.MapGroup("/api/books");

routes.MapGet("/", (string? search) =>
{
    IEnumerable<Book> matches = books;
    if (!string.IsNullOrWhiteSpace(search))
    {
        matches = books.Where(book =>
            book.Title.Contains(search, StringComparison.OrdinalIgnoreCase));
    }
    return Results.Ok(matches);
});

routes.MapGet("/{id:int}", (int id) => FindBook(books, id));

app.Run();

static IResult FindBook(List<Book> books, int id)
{
    Book? book = books.FirstOrDefault(item => item.Id == id);
    return book is null ? Results.NotFound() : Results.Ok(book);
}

public sealed record Book(int Id, string Title);
~~~

Examples:

- `GET /api/books` returns all three books.
- `GET /api/books?search=river` returns River Atlas.
- `GET /api/books/2` returns Small Systems.
- `GET /api/books/99` returns 404.
- `GET /api/books/not-an-id` does not match the integer route.

The list is in memory and is only for practice. A production app should read from a database and validate request sizes and filtering rules.

## Chapter recap

- ASP.NET Core selects endpoints based on HTTP method and path.
- Route values identify a resource; query values commonly shape a collection request.
- Constraints help match input shape but do not replace business validation.
- Route groups organize related endpoints.
- Return clear status codes for invalid input and missing data.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
