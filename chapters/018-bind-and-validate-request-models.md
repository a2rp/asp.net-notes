# Chapter 018 - Bind and Validate Request Models

Web requests arrive as text: a URL, headers, and sometimes a body. Model binding turns those pieces into C# values that an endpoint can use. Validation checks whether the values make sense before the application acts on them.

These are separate steps. Binding answers, "Can this request value be read as this C# value?" Validation answers, "Is the resulting value acceptable for this operation?"

## Where request values come from

A request can provide values in several places:

- **Route:** `/api/books/12` contains the id in the path.
- **Query string:** `/api/books?author=Leena&page=2` contains optional filters.
- **Headers:** values such as a request id or content type travel in headers.
- **Body:** JSON or form data carries larger structured input.
- **Services:** dependencies such as a service or database context are supplied by dependency injection.

A simple Minimal API can bind route and query values by parameter name:

~~~csharp
app.MapGet("/api/books/{id:int}", (int id, string? author) =>
    Results.Ok(new { id, author }));
~~~

For `/api/books/12?author=Leena`, the `id` comes from the route and `author` comes from the query string. A query value is optional here because its C# type is nullable. Add explicit rules if the application needs a default or requires it.

Use a clear route template and parameter type. If a route contains `/api/books/not-a-number`, the `:int` constraint prevents it from matching this endpoint. A route constraint helps routing, but it is not a replacement for business validation.

## Bind a JSON body to a request type

Use a request model to describe only the data a client is allowed to submit. This keeps input separate from database entities and avoids accepting fields that the client should not control.

~~~csharp
app.MapPost("/api/books", (CreateBookRequest input) =>
{
    if (string.IsNullOrWhiteSpace(input.Title))
    {
        return Results.BadRequest(new { error = "Title is required." });
    }

    var book = new { id = 1, title = input.Title.Trim(), input.Author };
    return Results.Created($"/api/books/{book.id}", book);
});

record CreateBookRequest(string Title, string Author);
~~~

A client sends JSON such as:

~~~json
{
  "title": "Small Steps in C#",
  "author": "Leena Rao"
}
~~~

The framework reads the JSON body and creates a `CreateBookRequest`. If the JSON cannot be parsed into the requested type, the request cannot be bound successfully. The endpoint still needs validation for empty strings, length limits, allowed values, and rules that depend on other fields.

## Use data annotations for reusable rules

Data annotations express common rules close to the input model. For example:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateBookRequest
{
    [Required]
    [StringLength(100, MinimumLength = 2)]
    public string Title { get; init; } = "";

    [Required]
    [StringLength(80)]
    public string Author { get; init; } = "";

    [Range(1, 5000)]
    public int PageCount { get; init; }
}
~~~

These attributes describe validation rules. Whether validation happens automatically depends on the application style and framework setup. In controller APIs with `[ApiController]`, invalid model state automatically produces a 400 response. In a Minimal API, add and configure the validation support for the target framework, or call a validator explicitly. Do not assume that adding an attribute alone guarantees validation in every endpoint style.

Here is a controller example with automatic model-state responses:

~~~csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;

[ApiController]
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    [HttpPost]
    public ActionResult<BookResponse> Create(CreateBookRequest input)
    {
        var created = new BookResponse(12, input.Title, input.Author, input.PageCount);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpGet("{id:int}")]
    public ActionResult<BookResponse> GetById(int id)
    {
        if (id != 12)
        {
            return NotFound();
        }

        return Ok(new BookResponse(12, "Small Steps in C#", "Leena Rao", 180));
    }
}

public sealed class CreateBookRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Title { get; init; } = "";

    [Required, StringLength(80)]
    public string Author { get; init; } = "";

    [Range(1, 5000)]
    public int PageCount { get; init; }
}

public sealed record BookResponse(int Id, string Title, string Author, int PageCount);
~~~

With `[ApiController]`, ASP.NET Core checks the model state before calling the action. A missing or too-long title receives a 400 response with validation details. A valid request reaches `Create`. `CreatedAtAction` returns a created status and a location that can be used to fetch the new item.

## Validate Minimal API input explicitly

If you want to keep a Minimal API independent of automatic validation packages or version-specific behavior, write a small validation step in the endpoint or call a dedicated validator service:

~~~csharp
app.MapPost("/api/books", (CreateBookRequest input) =>
{
    var errors = new List<string>();

    if (string.IsNullOrWhiteSpace(input.Title))
    {
        errors.Add("Title is required.");
    }
    else if (input.Title.Length > 100)
    {
        errors.Add("Title must be 100 characters or fewer.");
    }

    if (string.IsNullOrWhiteSpace(input.Author))
    {
        errors.Add("Author is required.");
    }

    if (errors.Count > 0)
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["input"] = errors.ToArray()
        });
    }

    return Results.Ok(new { message = "Input is valid." });
});

record CreateBookRequest(string? Title, string? Author);
~~~

`ValidationProblem` returns a structured validation response. For a real application, keep validation logic in a validator or application service when many endpoints share the same rules. Do not duplicate complex rules across multiple route handlers.

## Binding is not authorization

A submitted value can identify a record, but it does not prove that the caller may access that record. For example, receiving `ownerId` in a JSON body does not authorize the caller to assign a book to that owner. Take identity from the authenticated user when appropriate, then check permissions on the server.

Avoid binding a persistence entity directly from the request. A database entity may contain fields such as `IsAdmin`, `CreatedAt`, or `OwnerId` that a public caller must not set. A dedicated request type makes the allowed input explicit.

## Handle missing and malformed values

A robust endpoint distinguishes common cases:

- Missing required value: return a validation response such as 400.
- Malformed JSON or a value that cannot be converted: reject the request as invalid.
- Well-formed but nonexistent id: return 404.
- Valid request from a caller without permission: return 403.
- Valid request that conflicts with current state: return 409 when suitable.

The exact response format should be consistent across the application. Include enough information for the client to correct input, but do not return stack traces, internal database details, or secrets.

## Exercises with answers

1. **In `/api/books/12`, where does the `id` usually come from?**
   Answer: The route path.

2. **In `/api/books?page=3`, where does `page` come from?**
   Answer: The query string.

3. **Should the application bind a public create request directly to an entity that includes `IsAdmin`?**
   Answer: No. Use a request DTO containing only fields a caller is allowed to submit.

4. **What is the difference between binding and validation?**
   Answer: Binding converts request data to C# values. Validation checks whether those values satisfy input and business rules.

5. **What does `[Range(1, 5000)]` mean for `PageCount`?**
   Answer: Values must be between 1 and 5000 inclusive.

6. **A valid integer id is well formed but the record does not exist. Which response fits?**
   Answer: `404 Not Found`.

7. **Does `[Required]` guarantee automatic validation in every Minimal API setup?**
   Answer: No. Automatic validation depends on the endpoint style and configured framework support. Otherwise, validate explicitly.

## Solved coding challenge: validate a profile request

Create an endpoint that accepts a display name and age. The display name must have 2 to 40 non-whitespace characters, and age must be from 13 through 120. Return all validation problems together, or a confirmation response when the input is valid.

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapPost("/api/profiles", (CreateProfileRequest input) =>
{
    var errors = new Dictionary<string, string[]>();
    var name = input.DisplayName?.Trim();

    if (string.IsNullOrWhiteSpace(name) || name.Length < 2 || name.Length > 40)
    {
        errors["displayName"] = ["Display name must contain 2 to 40 characters."];
    }

    if (input.Age is < 13 or > 120)
    {
        errors["age"] = ["Age must be from 13 through 120."];
    }

    if (errors.Count > 0)
    {
        return Results.ValidationProblem(errors);
    }

    return Results.Ok(new
    {
        message = "Profile input is valid.",
        displayName = name,
        input.Age
    });
});

app.Run();

record CreateProfileRequest(string? DisplayName, int Age);
~~~

**Why this is a solution:** it trims the name before checking it, collects field-specific errors, rejects invalid input, and only produces the success response after both rules pass. The `int` age also has to bind successfully before this handler can run.

## Chapter recap

- Model binding reads route, query, header, and body values into C# parameters.
- Request DTOs make the accepted client input explicit.
- Binding and validation solve different problems.
- Controller APIs with `[ApiController]` automatically return validation errors for invalid model state.
- Minimal API validation must be configured for the chosen framework version or performed explicitly.
- Never use input binding as a substitute for authorization.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
