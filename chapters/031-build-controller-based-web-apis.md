# Chapter 031 - Build Controller-Based Web APIs

A controller-based API organizes HTTP endpoints into controller classes and action methods. This style is useful when an API has many related actions, when the team prefers attributes on controllers, or when the application benefits from controller conventions and filters.

ASP.NET Core supports both controller APIs and Minimal APIs. The choice is about organization and features, not whether an API can be professional or production-ready.

## Register and map API controllers

Add controller services and map controllers in the request pipeline:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.UseRouting();
app.MapControllers();
app.Run();
~~~

`AddControllers` registers API controller services. `MapControllers` maps attribute-routed controllers. Applications that also render MVC views commonly use `AddControllersWithViews` and add a conventional route for views.

## Create an API controller

A typical API controller inherits from `ControllerBase`, which provides HTTP result helpers without view-rendering behavior:

~~~csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    [HttpGet]
    public ActionResult<IReadOnlyList<BookResponse>> List()
    {
        IReadOnlyList<BookResponse> books =
        [
            new(12, "Small Steps in C#", "Leena Rao"),
            new(13, "Practical Web Patterns", "Noor Shah")
        ];

        return Ok(books);
    }
}

public sealed record BookResponse(int Id, string Title, string Author);
~~~

`[Route("api/books")]` declares the base path. `[HttpGet]` identifies the method. `ActionResult<T>` communicates that the action returns either a typed value or an MVC result such as 404.

The `[ApiController]` attribute enables API-specific behavior, including automatic responses for invalid model state, binding-source inference in many cases, and clearer client error responses. Make binding sources explicit when doing so improves readability.

## Read a resource and return not found

A GET-by-id action can return a typed object or a not-found result:

~~~csharp
[HttpGet("{id:int}")]
public ActionResult<BookResponse> GetById(int id)
{
    var book = FindBook(id);
    if (book is null)
    {
        return NotFound();
    }

    return book;
}
~~~

The `:int` constraint limits route matches to integer ids. A real action should load the record through an injected service and respect authorization rules. Do not return data merely because a caller knows an id.

## Create with a request DTO

A request DTO describes values the client may provide. Data annotations can validate common constraints:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateBookRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Title { get; init; } = "";

    [Required, StringLength(80)]
    public string Author { get; init; } = "";
}
~~~

With `[ApiController]`, invalid model state produces an automatic 400 validation response. A create action can return a created response:

~~~csharp
[HttpPost]
public ActionResult<BookResponse> Create(CreateBookRequest input)
{
    var created = new BookResponse(42, input.Title.Trim(), input.Author.Trim());
    return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
}
~~~

`CreatedAtAction` returns `201 Created`, a response body, and a `Location` that points to the get-by-id action. In a real application, call a service that persists the resource and use the id it returns.

Do not accept internal properties such as `IsAdmin`, `CreatedAt`, or ownership ids in a public DTO unless there is a deliberate and authorized reason. Do not bind database entities directly from clients.

## Update and delete resources

A PUT action commonly replaces a resource representation. Validate the route id and request, check that the resource exists, and apply authorization:

~~~csharp
[HttpPut("{id:int}")]
public IActionResult Replace(int id, UpdateBookRequest input)
{
    if (id < 1)
    {
        return BadRequest();
    }

    var updated = ReplaceBook(id, input);
    if (!updated)
    {
        return NotFound();
    }

    return NoContent();
}

public sealed record UpdateBookRequest(string Title, string Author);
~~~

A PATCH action changes selected fields. Define the patch format and behavior clearly; do not treat a partial object as a full replacement by accident. For a successful update without a response body, return `204 No Content` or another documented success result.

A delete action can return 204 after successful removal and 404 when the target does not exist:

~~~csharp
[HttpDelete("{id:int}")]
public IActionResult Delete(int id)
{
    return RemoveBook(id) ? NoContent() : NotFound();
}
~~~

Ensure repeat requests have a documented behavior. An idempotent DELETE can return 204 for an already-absent resource or return 404; choose a contract and apply it consistently.

## Use dependency injection and async actions

Inject a service into the controller instead of constructing it or accessing a database directly:

~~~csharp
[ApiController]
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    private readonly IBookService _books;

    public BooksController(IBookService books)
    {
        _books = books;
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<BookResponse>> GetById(
        int id,
        CancellationToken cancellationToken)
    {
        var book = await _books.GetByIdAsync(id, cancellationToken);
        if (book is null)
        {
            return NotFound();
        }

        return book;
    }
}
~~~

Register the service in `Program.cs`. Async actions let request threads remain available while I/O is in progress. Pass a cancellation token to operations that support it.

## Document responses and metadata

API documentation should accurately describe routes, parameters, request models, response types, and status codes. Use response metadata attributes where appropriate, and configure OpenAPI generation for the application. Do not claim the endpoint returns a response code that its implementation cannot produce.

A well-documented action has one clear purpose. Split unrelated actions into separate controllers or services when that improves the design, while avoiding excessive fragmentation.

## Exercises with answers

1. **What class is a common base for API controllers?**
   Answer: `ControllerBase`.

2. **What does `[ApiController]` provide?**
   Answer: API-specific behavior such as automatic invalid-model responses and binding conventions.

3. **What does `CreatedAtAction` return?**
   Answer: A 201 response with a location pointing to another action and the supplied response body.

4. **Why use request DTOs instead of binding a database entity?**
   Answer: They limit client-controlled fields and separate the API contract from persistence details.

5. **When should an action return `NoContent()`?**
   Answer: When an operation succeeded and there is intentionally no response body.

6. **What should happen when a GET-by-id service returns no resource?**
   Answer: The action should return `NotFound()`.

7. **Why pass a cancellation token to an async service call?**
   Answer: It allows downstream work to stop when the request is cancelled, where supported.

## Solved coding challenge: build an API for reminders

Create a controller with a GET-by-id and POST action. A new reminder has a required title, and successful creation returns a 201 response pointing to the GET action.

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/reminders")]
public sealed class RemindersController : ControllerBase
{
    private static readonly Dictionary<int, ReminderResponse> Reminders = new();
    private static int _nextId = 1;

    [HttpGet("{id:int}")]
    public ActionResult<ReminderResponse> GetById(int id)
    {
        return Reminders.TryGetValue(id, out var reminder)
            ? reminder
            : NotFound();
    }

    [HttpPost]
    public ActionResult<ReminderResponse> Create(CreateReminderRequest input)
    {
        var reminder = new ReminderResponse(_nextId++, input.Title.Trim(), false);
        Reminders[reminder.Id] = reminder;
        return CreatedAtAction(nameof(GetById), new { id = reminder.Id }, reminder);
    }
}

public sealed class CreateReminderRequest
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Title { get; init; } = "";
}

public sealed record ReminderResponse(int Id, string Title, bool IsComplete);
~~~

The static dictionary is a small demonstration only. Use a service and persistent database in a real app, and ensure concurrent writes are safe.

**Why this is a solution:** the route template identifies an individual reminder, `[ApiController]` applies model validation, creation returns 201 with a generated resource location, and the read action returns 404 for a missing id.

## Chapter recap

- Controller APIs group routes in classes and actions.
- `[ApiController]` supports convenient validation and binding behavior.
- Use DTOs for requests and responses, and return accurate status codes.
- Use injected services for persistence and business operations.
- Document all expected success and failure responses.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
