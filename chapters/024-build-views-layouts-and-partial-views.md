# Chapter 024 - Build Views, Layouts, and Partial Views

MVC views turn a controller's model into HTML. A layout supplies the shared shell of the site, such as the document head, navigation, and footer. A partial view renders a reusable fragment inside a larger view. Used together, these pieces reduce repeated markup and keep page structure predictable.

## Find the view for an action

By convention, the view for `BooksController.Index` is `Views/Books/Index.cshtml`. A view can also be shared with every controller from `Views/Shared`. Return a model with `View(model)` so the view can strongly type its data.

~~~csharp
public IActionResult Index()
{
    IReadOnlyList<BookCardViewModel> books = GetBooks();
    return View(books);
}
~~~

~~~cshtml
@model IReadOnlyList<BookCardViewModel>
<h1>Books</h1>
<p>@Model.Count titles are available.</p>
~~~

Prefer a declared `@model` type over loosely structured values. Strong typing helps the editor and compiler detect misspelled property names and makes the view's input clear.

## Create a shared layout

A layout provides the outer HTML document and a place where each view's content appears. A common MVC layout path is `Views/Shared/_Layout.cshtml`.

~~~cshtml
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@ViewData["Title"] - Book Corner</title>
    <link rel="stylesheet" href="~/css/site.css">
</head>
<body>
    <header>
        <a asp-controller="Home" asp-action="Index">Book Corner</a>
        <nav aria-label="Main navigation">
            <a asp-controller="Books" asp-action="Index">Books</a>
            <a asp-controller="Home" asp-action="About">About</a>
        </nav>
    </header>
    <main>
        @RenderBody()
    </main>
    <footer><small>Read, learn, and grow.</small></footer>
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
~~~

The view engine renders the selected view and places its content at `@RenderBody()`. A named section lets an individual view add page-specific markup, often scripts. The layout must render a section if a view defines it. Mark it optional when not every view supplies it.

`_ViewStart.cshtml` can select a default layout for views in its folder and child folders:

~~~cshtml
@{
    Layout = "_Layout";
}
~~~

A view may override its layout when there is a clear design reason. Avoid duplicating a full layout for a small visual difference. Consider a shared layout with a section or a small partial instead.

## Set page titles and metadata

A controller can set a title through `ViewData`:

~~~csharp
public IActionResult Index()
{
    ViewData["Title"] = "Browse books";
    return View(GetBooks());
}
~~~

Or the view can set it before rendering content:

~~~cshtml
@model IReadOnlyList<BookCardViewModel>
@{
    ViewData["Title"] = "Browse books";
}
<h1>Books</h1>
~~~

Use a consistent title strategy. For rich metadata, a typed page model or a deliberate view-data convention can be easier to maintain than adding many unrelated string keys.

## Build a partial view

A partial view is a small Razor view that renders part of a page. It is commonly named with a leading underscore, such as `_BookCard.cshtml`, and placed in a feature folder or `Views/Shared`.

`Views/Books/_BookCard.cshtml`:

~~~cshtml
@model BookCardViewModel
<article class="book-card">
    <h2>
        <a asp-controller="Books" asp-action="Details" asp-route-id="@Model.Id">
            @Model.Title
        </a>
    </h2>
    <p>By @Model.Author</p>
    <p>@Model.PageCount pages</p>
</article>
~~~

Use it from `Views/Books/Index.cshtml`:

~~~cshtml
@model IReadOnlyList<BookCardViewModel>
@{
    ViewData["Title"] = "Books";
}
<h1>Books</h1>
<div class="book-list">
@foreach (var book in Model)
{
    <partial name="_BookCard" model="book" />
}
</div>
~~~

A partial gets a specific model, which makes its required data visible. Avoid relying on many values hidden in `ViewData` or `ViewBag`. If a fragment needs a complex set of values, give it a dedicated view model.

Partial rendering is synchronous markup composition. If the fragment requires asynchronous data access, fetch the data before rendering or choose a component pattern designed for that work. Views and partials should not perform database queries.

## Use tag helpers to build links and forms

Tag helpers generate links and form attributes from route information. They reduce hard-coded URLs and keep route generation consistent.

~~~cshtml
<a asp-controller="Books" asp-action="Details" asp-route-id="@Model.Id">Details</a>
~~~

A form can target an action:

~~~cshtml
<form asp-controller="Books" asp-action="Search" method="get">
    <label for="term">Title</label>
    <input id="term" name="term" type="search">
    <button type="submit">Search</button>
</form>
~~~

For POST forms, the Form Tag Helper generates an antiforgery token for the request. The controller must validate it, either on the action or through an application policy.

## Show empty, loading, and error states

A view should clearly handle the state of its model:

~~~cshtml
@if (Model.Count == 0)
{
    <p>No books are available yet.</p>
}
else
{
    <ul>
    @foreach (var book in Model)
    {
        <li>@book.Title</li>
    }
    </ul>
}
~~~

A server-rendered view normally receives data after the request finishes, so a loading state may belong to client-side interactions rather than the initial render. Error states should provide useful next steps without exposing internal exception details.

Render untrusted values with ordinary Razor expressions. Razor HTML-encodes them by default. Avoid rendering user text through raw HTML APIs unless it has been safely sanitized for that exact use.

## Organize shared imports

`_ViewImports.cshtml` can import namespaces and enable tag helpers for views under its folder:

~~~cshtml
@using MyApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
~~~

Place common imports at `Views/_ViewImports.cshtml` so they apply to feature folders. A nested `_ViewImports.cshtml` can add or change settings for a smaller area. Keep imports purposeful so a view does not depend on surprising global state.

## Common view issues

- **The view is not found:** check the controller and action names and the conventional `Views/Controller/Action.cshtml` location.
- **A model property cannot be found:** compare the controller's model type with the view's `@model` declaration.
- **A partial is missing:** verify its name and location and use the partial tag helper or an explicit partial result.
- **A section causes a rendering error:** ensure the layout renders the section or marks it optional.
- **A link points to the wrong place:** use route tag helpers and verify the action and route values.
- **HTML from a user appears as markup:** remove raw rendering and use normal Razor output.

## Exercises with answers

1. **Where is the conventional view for `BooksController.Index`?**
   Answer: `Views/Books/Index.cshtml`.

2. **What does `@RenderBody()` do?**
   Answer: It inserts the current view's main content into its layout.

3. **What is the role of a partial view?**
   Answer: It renders a reusable portion of presentation markup, usually with a specific model.

4. **Why use a strongly typed `@model` declaration?**
   Answer: It documents the view's input and enables type checking and editor support.

5. **Can a partial safely query the database?**
   Answer: No. Load required data before rendering and pass it to the view.

6. **What happens if a view defines a section that the layout does not render?**
   Answer: Razor reports a section rendering error unless the section is handled as optional or rendered by the layout.

7. **Why prefer `asp-controller` and `asp-action` over a hand-built link?**
   Answer: Route tag helpers generate the URL consistently from the app's routing rules.

## Solved coding challenge: a reusable course card

Create a strongly typed partial view for a course, then render all courses from an index view. The view model is:

~~~csharp
public sealed record CourseCardViewModel(int Id, string Name, int LessonCount);
~~~

`Views/Courses/_CourseCard.cshtml`:

~~~cshtml
@model CourseCardViewModel
<article class="course-card">
    <h2>
        <a asp-controller="Courses" asp-action="Details" asp-route-id="@Model.Id">
            @Model.Name
        </a>
    </h2>
    <p>@Model.LessonCount lessons</p>
</article>
~~~

`Views/Courses/Index.cshtml`:

~~~cshtml
@model IReadOnlyList<CourseCardViewModel>
@{
    ViewData["Title"] = "Courses";
}
<h1>Courses</h1>
@if (Model.Count == 0)
{
    <p>No courses are available.</p>
}
else
{
    <div class="course-grid">
    @foreach (var course in Model)
    {
        <partial name="_CourseCard" model="course" />
    }
    </div>
}
~~~

**Why this is a solution:** the index view handles the collection and its empty state, while the partial owns the repeated card markup and receives one typed model at a time.

## Chapter recap

- MVC views render controller-supplied models.
- Layouts define shared document structure; partials render smaller reusable fragments.
- Use strongly typed models and route tag helpers.
- Prepare data before rendering instead of querying from a view.
- Preserve Razor's normal HTML encoding for untrusted values.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
