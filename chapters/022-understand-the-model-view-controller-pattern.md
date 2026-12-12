# Chapter 022 - Understand the Model View Controller Pattern

Model View Controller, or MVC, is a way to organize a web application into three cooperating roles. A user sends a request, a controller decides what action to take, a model or service supplies the application data and rules, and a view renders a response such as HTML.

MVC is useful when an application has many routes and presentation screens and you want a clear place for request handling, application behavior, and rendering. ASP.NET Core also supports Razor Pages and Minimal APIs. Choose the style that makes the application's boundaries easiest to understand.

## The three roles

- **Model:** represents application data and rules. In a small example it may be a view model or domain object. In a larger app, business behavior usually lives in domain types and services.
- **View:** describes the user interface, often as a Razor `.cshtml` file. It renders values prepared by the controller.
- **Controller:** receives an HTTP request, coordinates the work, and selects a result such as a view, redirect, or error response.

A controller should not become a place where every database query and business rule is written. It is the coordinator at the HTTP boundary. Move reusable operations into injected services.

## Follow a request through MVC

Suppose a browser requests `GET /Books/Details/12`:

1. ASP.NET Core receives the request and runs the configured middleware.
2. Routing matches the URL to the `BooksController` and its `Details` action.
3. Model binding converts the route segment `12` into an integer parameter.
4. The action asks a service for the book.
5. The action chooses a result. It might return a view, a 404, or a redirect.
6. If it returns a view, Razor combines the view with its view model to produce HTML.
7. ASP.NET Core sends the HTTP response to the browser.

This flow makes it easier to locate a problem. If a URL does not match, inspect routing. If a value is missing, inspect model binding. If the wrong data appears, inspect the service or view model. If the page is malformed, inspect the Razor view.

## Configure MVC

Register controllers with views and map their routes in `Program.cs`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
app.Run();
~~~

The conventional route means a URL can select a controller, action, and optional id. For example, `/Books/Details/12` maps to `BooksController.Details(12)`. A generated MVC project may add HTTPS redirection, authorization, exception handling, and other middleware. These examples focus on the essential pieces.

MVC can also use attribute routes, where a controller or action declares its route explicitly. Attribute routing is common for APIs and is also available for web pages.

## Create a controller and a view model

A controller is a public class whose name ends in `Controller`. An action is a public method that handles an HTTP request. Return action results rather than manually assembling an HTML string.

~~~csharp
using Microsoft.AspNetCore.Mvc;

public sealed class BooksController : Controller
{
    public IActionResult Index()
    {
        var books = new List<BookSummaryViewModel>
        {
            new(12, "Small Steps in C#", "Leena Rao"),
            new(13, "Practical Web Patterns", "Noor Shah")
        };

        return View(books);
    }
}

public sealed record BookSummaryViewModel(int Id, string Title, string Author);
~~~

The view model is a shape prepared for rendering. It need not match a database table. It can combine or format the information the page needs while leaving internal data fields out of the response.

The matching view is commonly located at `Views/Books/Index.cshtml`:

~~~cshtml
@model IReadOnlyList<BookSummaryViewModel>
<h1>Books</h1>
<ul>
@foreach (var book in Model)
{
    <li>
        <a asp-controller="Books" asp-action="Details" asp-route-id="@book.Id">
            @book.Title
        </a>
        <span>by @book.Author</span>
    </li>
}
</ul>
~~~

`return View(books)` looks for a view that matches the controller and action by convention. The model is available to the view through `Model`. The anchor tag helper generates a route to the chosen action.

## Return different kinds of results

An action can return multiple kinds of MVC results:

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

`BadRequest()` returns 400, `NotFound()` returns 404, and `View(book)` renders a view with a model. A successful form post may return `RedirectToAction` to follow the Post/Redirect/Get pattern. Use the result that matches the outcome rather than returning a success view for every case.

Controller action parameters can bind route values and query parameters by convention. For a URL like `/Books?author=Leena`, an action can accept `string? author`. Use request models for complex input rather than a long list of unrelated parameters.

## Keep responsibilities clear

A useful separation is:

- The controller handles HTTP concerns: routes, status codes, model state, and choosing the response.
- The application service handles use-case coordination and business operations.
- The data access layer reads and writes persistent data.
- The view model carries data specifically needed by the view.
- The view renders the prepared model and keeps logic focused on presentation.

For example, a `BooksController` should call `IBookService.GetByIdAsync(id)` rather than embedding a large SQL query. The service can be reused by another controller or a background task. The view should not call the service directly.

Do not add layers just to increase file count. For a tiny learning sample, an in-memory list may be enough. As behavior grows, clear boundaries make change and testing easier.

## MVC and Razor Pages

Both MVC and Razor Pages can render Razor HTML, use dependency injection, bind requests, validate input, and return redirects. Their organization differs:

- Razor Pages groups request handling around a page and its page model.
- MVC groups request handling around controllers and actions, then associates actions with views.

A page-oriented application with many related form screens may feel natural as Razor Pages. A route-rich application with many actions operating on common resources may fit MVC. Both can coexist in an application when there is a clear reason, but using one primary style often keeps a small project simpler.

## Exercises with answers

1. **Which MVC part receives and coordinates an HTTP request?**
   Answer: The controller.

2. **Which part renders the page's HTML?**
   Answer: The view, usually a Razor `.cshtml` file.

3. **Where should shared business rules normally live?**
   Answer: In application or domain services and types, not copied into controllers or views.

4. **What conventional URL can map to `BooksController.Details(12)`?**
   Answer: `/Books/Details/12`.

5. **What does `return View(books)` do?**
   Answer: It selects a view for the action and supplies `books` as the view model.

6. **When is `NotFound()` appropriate?**
   Answer: When the requested resource does not exist or should be reported as unavailable.

7. **How is MVC organization different from Razor Pages?**
   Answer: MVC groups handlers in controllers and maps them to views. Razor Pages groups handlers with each page.

## Solved coding challenge: create a book catalog page

Build an MVC action that produces a typed list of book summaries, then show the title and author in a Razor view.

Controller:

~~~csharp
using Microsoft.AspNetCore.Mvc;

public sealed class CatalogController : Controller
{
    public IActionResult Index()
    {
        IReadOnlyList<CatalogBookViewModel> books = new List<CatalogBookViewModel>
        {
            new(21, "Everyday C#", "Mina Patel"),
            new(22, "Web Projects Step by Step", "Ishan Verma")
        };

        return View(books);
    }
}

public sealed record CatalogBookViewModel(int Id, string Title, string Author);
~~~

View at `Views/Catalog/Index.cshtml`:

~~~cshtml
@model IReadOnlyList<CatalogBookViewModel>
<h1>Catalog</h1>
@if (Model.Count == 0)
{
    <p>No books are available.</p>
}
else
{
    <ul>
    @foreach (var book in Model)
    {
        <li><strong>@book.Title</strong> by @book.Author</li>
    }
    </ul>
}
~~~

**Why this is a solution:** the controller prepares a typed presentation model and selects a view. The view handles empty and populated states and renders model values using normal Razor encoding.

## Chapter recap

- MVC separates request coordination, application data and rules, and presentation.
- Controllers select results, services handle reusable application work, and views render prepared data.
- Conventional routing maps controller, action, and optional id segments.
- View models describe exactly what a screen needs.
- Choose MVC or Razor Pages based on how the app's requests and screens are organized.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
