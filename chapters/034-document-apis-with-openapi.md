# Chapter 034 - Document APIs with OpenAPI

An API is easier to use when its contract is written down. OpenAPI is a machine-readable description of HTTP endpoints, parameters, request bodies, responses, and security requirements. Tools can use the document to display API operations, generate client code, or help teams review changes.

OpenAPI describes the API contract. It does not implement the endpoint, secure it, or guarantee that the documentation matches the running code. Keep documentation metadata close to the route and test that the generated document reflects actual behavior.

## What an API document describes

An OpenAPI document can include:

- Paths and HTTP methods, such as `GET /api/books/{id}`.
- Route and query parameters, including their types and whether they are required.
- Request body schemas for POST, PUT, or PATCH operations.
- Response schemas and status codes, such as 200, 201, 400, and 404.
- Authentication schemes and other relevant metadata.
- Operation summaries, descriptions, and identifiers.

For example, an endpoint that creates a task should describe the accepted request fields and a 201 response containing the created task. If the implementation also returns validation errors, document the 400 response too.

## Generate a document for Minimal APIs

In current ASP.NET Core templates, OpenAPI generation for Minimal APIs is provided through the `Microsoft.AspNetCore.OpenApi` package. Add the package to the project when the template does not already include it. Then register document generation and map the document endpoint:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();

var app = builder.Build();
app.MapOpenApi();

app.MapGet("/api/books/{id:int}", (int id) =>
    Results.Ok(new BookResponse(id, "Learning ASP.NET Core")))
    .WithName("GetBookById")
    .WithSummary("Get a book by its id")
    .WithDescription("Returns one book when it exists.")
    .Produces<BookResponse>(StatusCodes.Status200OK)
    .ProducesProblem(StatusCodes.Status404NotFound);

app.Run();

record BookResponse(int Id, string Title);
~~~

`AddOpenApi` registers document generation. `MapOpenApi` exposes the generated document endpoint, commonly under an OpenAPI path. Check the configured route pattern for the project. The generated document is not automatically a visual interactive interface. A documentation UI is a separate choice and may require an additional package.

Keep development-only documentation endpoints private or disabled in production if the API contract should not be publicly discoverable. The document itself should not contain secrets.

## Add endpoint metadata

Minimal API route handlers can add metadata through fluent calls. A summary helps a person scan the available operations. Response metadata describes expected statuses and body types.

~~~csharp
app.MapPost("/api/books", (CreateBookRequest input) =>
{
    var book = new BookResponse(42, input.Title);
    return Results.Created($"/api/books/{book.Id}", book);
})
.WithName("CreateBook")
.WithSummary("Create a book")
.Produces<BookResponse>(StatusCodes.Status201Created)
.ProducesValidationProblem();

record CreateBookRequest(string Title);
record BookResponse(int Id, string Title);
~~~

Do not add metadata that disagrees with the handler. If the code returns 404, include that response. If validation can fail, document the validation response. Names should be unique and stable because generated client tools may use them as operation identifiers.

## Describe controller APIs

Controller APIs can use API Explorer metadata and an OpenAPI document generator. Registering MVC controllers makes endpoints discoverable, while a document generator turns the descriptions into an OpenAPI file. The exact package and configuration depend on the app's ASP.NET Core version and chosen tooling.

Use attributes such as `[ProducesResponseType]` to make response contracts explicit:

~~~csharp
[ApiController]
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    [HttpGet("{id:int}", Name = "GetBookById")]
    [ProducesResponseType<BookResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public ActionResult<BookResponse> GetById(int id)
    {
        if (id != 42)
        {
            return NotFound();
        }

        return new BookResponse(42, "Learning ASP.NET Core");
    }
}

public sealed record BookResponse(int Id, string Title);
~~~

Use XML comments or supported metadata attributes for operation details when helpful. Keep comments accurate and concise. Documentation comments should explain behavior and constraints, not repeat the method name.

## Understand schemas and examples

A schema describes the shape of a JSON value. A request model such as:

~~~csharp
public sealed record CreateTaskRequest(string Title, DateOnly DueDate);
~~~

can be represented as an object with a string `title` and a date `dueDate`. Add validation and nullability information so clients know which fields are required. Provide examples when they clarify an unusual format or rule.

Do not expose internal database entities simply to make a schema generator discover properties. Create request and response DTOs that express the public contract. Avoid including internal flags, private identifiers, or security-sensitive fields.

## Secure the documentation endpoint

An OpenAPI document can reveal route names, schemas, or operational details. Whether to expose it publicly depends on the application. The document does not grant access to the underlying endpoints, but it may help a user understand the API surface.

Do not put credentials, internal hostnames, production tokens, or private user data in descriptions or examples. If the document endpoint is restricted, apply the same intentional authentication and authorization configuration as other endpoints. Test its exposure in every deployed environment.

## Keep documentation in sync

Generated documentation can become stale if metadata is missing or incorrect. A simple review should verify:

1. Every public route appears with the correct method and path.
2. Route and query parameters have accurate types and required status.
3. Request and response schemas match the JSON actually sent.
4. Error and success statuses are represented.
5. Authentication requirements are visible where relevant.
6. Examples contain safe, realistic sample data.

You can add a test that retrieves the generated document and verifies important paths or response metadata. Treat compatibility changes to the contract as changes that need review.

## Exercises with answers

1. **What is OpenAPI used to describe?**
   Answer: An HTTP API's paths, operations, parameters, request and response shapes, statuses, and relevant security metadata.

2. **Does an OpenAPI document secure the endpoints it describes?**
   Answer: No. Endpoint authorization must be configured separately.

3. **In Minimal APIs, what does `AddOpenApi` do?**
   Answer: It registers services for generating an OpenAPI document.

4. **What does `MapOpenApi` do?**
   Answer: It maps an endpoint that serves the generated document.

5. **Is a visual interactive API UI automatically the same thing as an OpenAPI document?**
   Answer: No. A document and a visual UI are separate things.

6. **Why should operation names be unique and stable?**
   Answer: Tools may use them as operation identifiers when generating clients or referring to operations.

7. **Why use request and response DTOs?**
   Answer: They define a deliberate public contract without exposing internal persistence fields.

## Solved coding challenge: document a reminders endpoint

Add OpenAPI metadata for a GET endpoint that returns a reminder or a 404. Make the operation easy to scan and describe the response type.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();
var app = builder.Build();
app.MapOpenApi();

app.MapGet("/api/reminders/{id:int}", (int id) =>
{
    if (id != 3)
    {
        return Results.NotFound();
    }

    return Results.Ok(new ReminderResponse(3, "Review notes", false));
})
.WithName("GetReminderById")
.WithSummary("Get a reminder")
.WithDescription("Returns the reminder identified by the route id.")
.Produces<ReminderResponse>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status404NotFound);

app.Run();

record ReminderResponse(int Id, string Title, bool IsComplete);
~~~

Add the OpenAPI package if the project template does not include it. The generated document should now describe the route, integer id, 200 response schema, and 404 response. The endpoint still needs real persistence and authorization in a production system.

**Why this is a solution:** document generation is registered, the document endpoint is mapped, and the operation includes a stable name, summary, response schema, and missing-resource status.

## Chapter recap

- OpenAPI describes an API contract in a machine-readable form.
- ASP.NET Core can generate a document from endpoint definitions and metadata.
- A documentation UI is separate from the OpenAPI document.
- Keep response metadata accurate, schemas intentional, and examples safe.
- Documentation does not replace authentication, authorization, or endpoint tests.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
