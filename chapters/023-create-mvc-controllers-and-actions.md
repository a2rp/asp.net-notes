# Chapter 023 - Create MVC Controllers and Actions

An MVC controller is a class that receives requests for related routes. Its public action methods decide how to respond. ASP.NET Core uses routing and model binding to select an action and supply its parameters.

Controllers work best as focused request coordinators. An action should validate the request, call the appropriate service, and return a response. Move reusable business rules and data access into services so they can be tested and used from other parts of the application.

## Create a controller

A controller usually inherits from `Controller` when it needs MVC helpers such as `View`, `RedirectToAction`, `NotFound`, or `BadRequest`.

~~~csharp
using Microsoft.AspNetCore.Mvc;

public sealed class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }

    public IActionResult About()
    {
        ViewData["Title"] = "About this app";
        return View();
    }
}
~~~

By convention, `HomeController` maps to the `Home` controller name. `Index` is often used as the default action. With the conventional route from the previous chapter, `/Home/About` can select `About`.

Avoid exposing internal helper methods as actions. Mark non-action public methods with `[NonAction]`, or keep them private or protected. An action should represent a request that the application intentionally supports.

## Return action results

An action result describes what ASP.NET Core should send. Common results include:

- `View(model)` to render an MVC view.
- `RedirectToAction(...)` to redirect to another action.
- `NotFound()` for a missing resource.
- `BadRequest()` for invalid request data.
- `Ok(value)` for a successful API response.
- `NoContent()` when an operation succeeds without a response body.

~~~csharp
public IActionResult Details(int id)
{
    if (id <= 0)
    {
        return BadRequest();
    }

    var book = FindBook(id);
    if (book is null)
    {
        return NotFound();
    }

    return View(book);
}
~~~

The route can bind `id` from `/Books/Details/42`. Always handle the not-found case. A syntactically valid route parameter does not guarantee the record exists.

## Use attribute routing

Conventional routing uses a shared route pattern. Attribute routing puts route templates on controllers and actions. It makes a controller's public URLs visible near the code that handles them.

~~~csharp
using Microsoft.AspNetCore.Mvc;

[Route("books")]
public sealed class BooksController : Controller
{
    [HttpGet]
    public IActionResult Index()
    {
        return View();
    }

    [HttpGet("{id:int}")]
    public IActionResult Details(int id)
    {
        return Content($"Book id: {id}");
    }

    [HttpGet("by-author/{author}")]
    public IActionResult ByAuthor(string author)
    {
        return Content($"Books by {author}");
    }
}
~~~

`[Route("books")]` provides a common prefix. `[HttpGet("{id:int}")]` adds a route with an integer id and restricts it to GET requests. Attribute templates can use route parameters and constraints.

If you use attribute routes, ensure the routes are mapped. `app.MapControllers()` maps attribute-routed controllers. Conventional routes are typically added with `MapControllerRoute`.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
var app = builder.Build();
app.UseRouting();
app.MapControllers();
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
app.Run();
~~~

An app can use both attribute routes and a conventional route, but define them intentionally and test that URLs resolve to the expected actions.

## Bind action parameters

Simple parameters can come from route or query values. For example, an action `Details(int id)` can receive an id from a route, while `Search(string? term)` can receive a query value such as `?term=lamp`.

Use binding attributes when the source needs to be explicit:

~~~csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/books")]
public sealed class BooksApiController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get([FromRoute] int id, [FromQuery] bool includeReviews = false)
    {
        return Ok(new { id, includeReviews });
    }

    [HttpPost]
    public IActionResult Create([FromBody] CreateBookRequest input)
    {
        return Created("/api/books/42", input);
    }
}

public sealed record CreateBookRequest(string Title, string Author);
~~~

`[FromRoute]`, `[FromQuery]`, and `[FromBody]` show the intended source. `[FromHeader]` can bind a header value, and `[FromForm]` can bind form fields. A request body is generally read once, so avoid declaring multiple complex body parameters in the same action.

For MVC views, a dedicated input model is often clearer than many separate action parameters. It also gives validation attributes a natural home.

## Inject a service

Use constructor injection to make dependencies clear:

~~~csharp
public sealed class BooksController : Controller
{
    private readonly IBookService _books;

    public BooksController(IBookService books)
    {
        _books = books;
    }

    public async Task<IActionResult> Details(int id, CancellationToken cancellationToken)
    {
        var book = await _books.GetByIdAsync(id, cancellationToken);
        if (book is null)
        {
            return NotFound();
        }

        return View(book);
    }
}
~~~

Register the implementation in dependency injection, for example `builder.Services.AddScoped<IBookService, BookService>();`. The action awaits the service rather than blocking on `.Result`. The service owns the application operation; the controller owns the HTTP decision about what to return.

## Process a form and redirect

A typical MVC form uses a GET action to display the form and a POST action to process it. The `[HttpGet]` and `[HttpPost]` attributes distinguish the actions.

~~~csharp
[HttpGet]
public IActionResult Create()
{
    return View(new CreateBookInput());
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(
    CreateBookInput input,
    CancellationToken cancellationToken)
{
    if (!ModelState.IsValid)
    {
        return View(input);
    }

    var id = await _books.CreateAsync(input, cancellationToken);
    return RedirectToAction(nameof(Details), new { id });
}
~~~

The view should use a POST form and tag helpers, which include the antiforgery token. If model state is invalid, returning the view preserves the submitted values and error messages. After a successful write, redirecting prevents a refresh from repeating the POST.

## Protect actions

Do not rely on an obscure URL to protect an action. Use authentication and authorization policies where access is restricted. Validate input, check that the caller can act on the target resource, and avoid mass assignment by binding only to a purpose-built request type.

For browser form actions, protect against cross-site request forgery with antiforgery validation. `[ValidateAntiForgeryToken]` can be applied to a POST action, and MVC applications can configure a global antiforgery policy. The form should render the matching token.

## Exercises with answers

1. **What is the conventional controller class name for routes under `Books`?**
   Answer: `BooksController`.

2. **Which result should a controller return if a requested record does not exist?**
   Answer: Usually `NotFound()`.

3. **What does `[HttpPost]` indicate?**
   Answer: The action is selected for POST requests that match its route.

4. **Which mapping method maps attribute-routed controllers?**
   Answer: `app.MapControllers()`.

5. **Why inject a service into the controller?**
   Answer: To keep application operations separate from HTTP handling and make dependencies explicit.

6. **What should an action do when `ModelState.IsValid` is false?**
   Answer: Avoid saving, return the form view or a validation response, and show the errors.

7. **Why use `nameof(Details)` in a redirect?**
   Answer: It refers to the action name safely during refactoring, instead of repeating a string literal.

## Solved coding challenge: a task controller

Implement an MVC controller with a list action and a details action. The sample service returns a task when its id is 7 and no result otherwise.

~~~csharp
using Microsoft.AspNetCore.Mvc;

public interface ITaskService
{
    Task<TaskSummary?> GetByIdAsync(int id, CancellationToken cancellationToken);
}

public sealed record TaskSummary(int Id, string Title, bool IsComplete);

public sealed class TasksController : Controller
{
    private readonly ITaskService _tasks;

    public TasksController(ITaskService tasks)
    {
        _tasks = tasks;
    }

    [HttpGet]
    public IActionResult Index()
    {
        return View(new[]
        {
            new TaskSummary(7, "Read the first chapter", false)
        });
    }

    [HttpGet("tasks/{id:int}")]
    public async Task<IActionResult> Details(int id, CancellationToken cancellationToken)
    {
        var task = await _tasks.GetByIdAsync(id, cancellationToken);
        if (task is null)
        {
            return NotFound();
        }

        return View(task);
    }
}
~~~

Register an `ITaskService` implementation in dependency injection before running this sample. `Index` would normally retrieve its list from the same service. The example shows how constructor injection and action results fit together.

**Why this is a solution:** the controller receives a dependency, returns a view for a collection, binds the `id` route value, and responds with 404 when the service finds no task.

## Chapter recap

- A controller groups related HTTP actions.
- Action results express the response without hand-building the HTTP exchange.
- Use route attributes and HTTP method attributes to define endpoints clearly.
- Inject services and await I/O instead of embedding large operations in actions.
- Validate form input, check authorization, and use antiforgery protection for browser posts.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
