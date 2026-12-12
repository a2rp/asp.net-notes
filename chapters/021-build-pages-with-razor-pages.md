# Chapter 021 - Build Pages with Razor Pages

Razor Pages is an ASP.NET Core framework for building page-focused web applications. Each page usually has a `.cshtml` file for HTML and Razor markup, plus a `.cshtml.cs` file for the C# page model. The page model handles requests, prepares data, validates input, and calls application services.

Razor Pages is a good fit when the application is organized around pages and forms. It uses routing, model binding, dependency injection, validation, and Razor rendering without requiring a separate controller and view for every page.

## Enable Razor Pages

In a standard web app, register Razor Pages and map them in `Program.cs`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRazorPages();

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.MapRazorPages();
app.Run();
~~~

The order of middleware matters. Static file handling and routing are added to the pipeline, and `MapRazorPages` adds the page endpoints. A generated Razor Pages project may include additional middleware for HTTPS redirection, authorization, and environment-specific error handling.

Razor Pages normally live in a `Pages` folder. The root page is `Pages/Index.cshtml`. A page can be reached through its file path, such as `/About` for `Pages/About.cshtml`.

## Create a page and page model

`Pages/Welcome.cshtml`:

~~~cshtml
@page
@model WelcomeModel
@{
    ViewData["Title"] = "Welcome";
}

<h1>@Model.Heading</h1>
<p>@Model.Message</p>
~~~

`Pages/Welcome.cshtml.cs`:

~~~csharp
using Microsoft.AspNetCore.Mvc.RazorPages;

public sealed class WelcomeModel : PageModel
{
    public string Heading { get; private set; } = "Welcome";
    public string Message { get; private set; } = "Your first Razor Page is ready.";

    public void OnGet()
    {
        // Prepare page data for a GET request.
    }
}
~~~

`@page` makes the file routable. `@model` connects the markup to its page model. The framework calls `OnGet` for a GET request and then renders the `.cshtml` page. Properties prepared by the handler are available through `Model`.

Keep a page model focused on the page's request handling. If multiple pages need the same business operation, move it into an application service and inject that service rather than copying the logic.

## Understand page handlers

A handler method starts with `On` followed by the HTTP method. `OnGet` handles GET. `OnPost` handles POST. Named handlers add another part to the name, such as `OnPostComplete`.

~~~csharp
public void OnGet()
{
    // Show the page.
}

public IActionResult OnPost()
{
    // Process a regular form submission.
    return RedirectToPage("Index");
}

public IActionResult OnPostComplete(int id)
{
    // Process a form that requests completion of one item.
    return RedirectToPage();
}
~~~

A handler can return `void` or `Task` for straightforward rendering, or an action result when it needs to redirect, return a not-found response, or select another result. Use `async Task<IActionResult>` when the handler awaits asynchronous I/O such as a database call.

A form can select a named handler with the `asp-page-handler` tag helper. For example, `<button asp-page-handler="Complete">Mark complete</button>` posts to the `OnPostComplete` handler. Keep distinct actions clear and make sure each handler checks authorization and validates its input.

## Bind form data

Use `[BindProperty]` on a property that receives form input:

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public sealed class SubscribeModel : PageModel
{
    [BindProperty]
    public SubscribeInput Input { get; set; } = new();

    public string? Message { get; private set; }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        Message = $"Thanks, {Input.Email}. Your request was received.";
        return Page();
    }

    public sealed class SubscribeInput
    {
        [Required, EmailAddress]
        public string Email { get; set; } = "";
    }
}
~~~

The corresponding markup can use `asp-for` to generate names and ids consistently:

~~~cshtml
@page
@model SubscribeModel

<h1>Subscribe</h1>
<form method="post">
    <div asp-validation-summary="ModelOnly"></div>
    <label asp-for="Input.Email"></label>
    <input asp-for="Input.Email" autocomplete="email">
    <span asp-validation-for="Input.Email"></span>
    <button type="submit">Subscribe</button>
</form>
@if (Model.Message is not null)
{
    <p role="status">@Model.Message</p>
}
~~~

Razor Pages supports server validation through model state. The form tag helper also adds an antiforgery token to POST forms. Client-side validation may improve the experience, but the server remains responsible for validation.

## Route values and page URLs

The `@page` directive can include route parameters. A page at `Pages/Books/Details.cshtml` may declare `@page "{id:int}"` and receive the id in its handler:

~~~cshtml
@page "{id:int}"
@model DetailsModel
<h1>Book @Model.Id</h1>
~~~

~~~csharp
public sealed class DetailsModel : PageModel
{
    public int Id { get; private set; }

    public IActionResult OnGet(int id)
    {
        Id = id;
        return Page();
    }
}
~~~

A link can use the page tag helper, such as `<a asp-page="/Books/Details" asp-route-id="12">View book</a>`. This avoids manually concatenating a URL and helps when route patterns change.

If a valid id has no matching data, return `NotFound()` rather than rendering a blank page. A route constraint checks the URL shape; it does not prove that the resource exists or that the caller may see it.

## Use dependency injection from a page model

A page model can receive a registered service through its constructor:

~~~csharp
public sealed class BooksModel : PageModel
{
    private readonly IBookService _books;

    public BooksModel(IBookService books)
    {
        _books = books;
    }

    public IReadOnlyList<BookSummary> Items { get; private set; } = [];

    public async Task OnGetAsync(CancellationToken cancellationToken)
    {
        Items = await _books.GetSummariesAsync(cancellationToken);
    }
}
~~~

The service registration belongs in `Program.cs`, for example `builder.Services.AddScoped<IBookService, BookService>();`. The service can coordinate data access and business rules. The page model should coordinate the HTTP page request and provide values for rendering.

Use asynchronous methods for I/O. Do not block with `.Result` or `.Wait()`, which can waste request threads and make problems harder to diagnose.

## Redirect after a successful POST

When a form changes data, a common flow is Post/Redirect/Get. The server handles the POST, saves the change, and redirects to a GET page. Refreshing the result page then does not resubmit the original form.

~~~csharp
public async Task<IActionResult> OnPostAsync(CancellationToken cancellationToken)
{
    if (!ModelState.IsValid)
    {
        return Page();
    }

    await _books.AddAsync(Input, cancellationToken);
    return RedirectToPage("Index");
}
~~~

Return `Page()` when validation fails so the page can show errors. Redirect after successful processing when a repeated POST would otherwise be confusing or harmful. If a creation page needs to show a confirmation, use a safe status message or a dedicated result page.

## Exercises with answers

1. **Which file makes a Razor file into a page with a route?**
   Answer: The `.cshtml` file with the `@page` directive.

2. **What method handles a GET request by convention?**
   Answer: `OnGet` or its asynchronous form `OnGetAsync`.

3. **How does a page receive posted form fields in a property?**
   Answer: Mark a bindable property with `[BindProperty]` and check `ModelState` before processing it.

4. **What is the benefit of Post/Redirect/Get?**
   Answer: The browser reaches a GET result after the POST, so refreshing the result does not normally resubmit the form.

5. **Should a page model contain database logic copied from several other pages?**
   Answer: No. Put shared business or data operations in an injected service.

6. **What does `RedirectToPage("Index")` do?**
   Answer: It returns a redirect to the specified Razor Page.

7. **Does `{id:int}` confirm that a record exists?**
   Answer: No. It only constrains the route value to an integer shape. The handler must still look up the record.

## Solved coding challenge: a reading list page

Create a Razor Page that displays a reading list. On GET, show two sample items. On POST, validate a new title, add it, and redirect to the page. This in-memory version is for learning only.

`Pages/ReadingList.cshtml.cs`:

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public sealed class ReadingListModel : PageModel
{
    private static readonly List<string> Titles = ["C# Basics", "Web App Notes"];

    [BindProperty]
    public NewReadingInput Input { get; set; } = new();

    public IReadOnlyList<string> Items => Titles;

    public void OnGet()
    {
    }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        Titles.Add(Input.Title.Trim());
        return RedirectToPage();
    }

    public sealed class NewReadingInput
    {
        [Required, StringLength(80, MinimumLength = 2)]
        public string Title { get; set; } = "";
    }
}
~~~

`Pages/ReadingList.cshtml`:

~~~cshtml
@page
@model ReadingListModel
<h1>Reading list</h1>
<ul>
@foreach (var title in Model.Items)
{
    <li>@title</li>
}
</ul>
<form method="post">
    <label asp-for="Input.Title">New title</label>
    <input asp-for="Input.Title">
    <span asp-validation-for="Input.Title"></span>
    <button type="submit">Add title</button>
</form>
~~~

**Why this is a solution:** the GET handler renders page data, the POST binds and validates a dedicated input model, invalid values return to the form, and a valid value is added before redirecting. A production version should use an injected persistent service, not static in-memory state.

## Chapter recap

- A Razor Page pairs markup with a page model.
- `OnGet` and `OnPost` handle requests by convention.
- Use binding, model-state validation, tag helpers, and antiforgery protection for forms.
- Use injected services for shared application operations.
- Redirect after successful state-changing posts when appropriate.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
