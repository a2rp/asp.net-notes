# Chapter 020 - Write, Render, and Reuse Razor Syntax

Razor is the view syntax used by Razor Pages and MVC views. It combines HTML with C# expressions. ASP.NET Core evaluates the C# on the server and sends the resulting HTML to the browser. The browser does not receive the server-side C# source.

Razor files commonly use `.cshtml`. Inside a `.cshtml` file, HTML is the default. The `@` character tells Razor that C# syntax follows.

## Render a value

Use an expression to display a value:

~~~cshtml
@{
    var learnerName = "Mina";
    var completedLessons = 4;
}

<h1>Welcome, @learnerName</h1>
<p>You completed @completedLessons lessons.</p>
~~~

Razor converts the values to HTML output. Standard Razor expressions are HTML-encoded, which helps prevent a value such as `<script>` from being interpreted as markup. Keep this protection by avoiding raw HTML rendering for untrusted values.

An expression can also be formatted:

~~~cshtml
<p>Total: @Model.Total.ToString("C")</p>
<p>Updated: @Model.UpdatedAt.ToString("yyyy-MM-dd")</p>
~~~

Formatting depends on the value and current culture. For user-facing dates and numbers, consider localization rules rather than assuming every reader uses the same format.

## Use code blocks and directives

A code block begins with `@{` and ends with `}`. It runs on the server but does not directly emit its statements as page text.

~~~cshtml
@{
    var title = "Today's tasks";
    var isEmpty = Model.Tasks.Count == 0;
}

<h1>@title</h1>
~~~

Directives configure the Razor file. Common examples include:

- `@page` makes a Razor file a routable Razor Page.
- `@model` identifies the page model or view model type.
- `@using` imports a namespace.
- `@inject` makes a registered service available to the view, though application behavior usually belongs in a page model, controller, or service.

A Razor Page often starts like this:

~~~cshtml
@page
@model TasksModel

<h1>Tasks</h1>
~~~

## Use conditions and loops

Razor supports ordinary C# control flow. The markup inside a branch is rendered only when that branch runs.

~~~cshtml
@if (Model.Tasks.Count == 0)
{
    <p>No tasks yet. Add your first task.</p>
}
else
{
    <ul>
    @foreach (var task in Model.Tasks)
    {
        <li>@task.Title</li>
    }
    </ul>
}
~~~

Keep view logic small and easy to read. A view can choose between presentation states, but it should not query a database, make network calls, or contain complex business rules. Prepare the data in the page model, controller, or application service.

A loop can render a table:

~~~cshtml
<table>
    <thead>
        <tr><th>Title</th><th>Status</th></tr>
    </thead>
    <tbody>
    @foreach (var task in Model.Tasks)
    {
        <tr>
            <td>@task.Title</td>
            <td>@(task.IsComplete ? "Done" : "Open")</td>
        </tr>
    }
    </tbody>
</table>
~~~

Parentheses help Razor understand a C# expression embedded in text or markup. The ternary expression above chooses one of two labels.

## Render safe attributes and conditional content

Razor can render attribute values from a model:

~~~cshtml
<a href="@Model.DetailsUrl">View details</a>
<img src="@Model.ImagePath" alt="@Model.ImageDescription">
~~~

Only render URLs and values that your application has validated for their purpose. HTML encoding is not a substitute for URL validation or authorization. For example, do not allow an untrusted `javascript:` URL in a link.

A conditional attribute can be built in C# and rendered clearly:

~~~cshtml
@{
    var buttonClass = Model.IsReady ? "button button-ready" : "button button-disabled";
}

<button class="@buttonClass" disabled="@(Model.IsReady ? null : "disabled")">
    Continue
</button>
~~~

When conditional attributes become difficult to follow, move the decision into the view model as a simple display property, or use a small partial view or tag helper.

## Reuse page layouts

A layout provides a shared outer structure such as a header, navigation, and footer. Razor Pages commonly use `Pages/Shared/_Layout.cshtml` and configure it through `_ViewStart.cshtml`:

`Pages/_ViewStart.cshtml`:

~~~cshtml
@{
    Layout = "_Layout";
}
~~~

`Pages/Shared/_Layout.cshtml`:

~~~cshtml
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@ViewData["Title"] - Study Hub</title>
</head>
<body>
    <header><a asp-page="/Index">Study Hub</a></header>
    <main>
        @RenderBody()
    </main>
    <footer>Learning one step at a time</footer>
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
~~~

Each page's content appears at `@RenderBody()`. A page can provide an optional scripts section, but the section name must match the layout.

A Razor Page can set its title and add a small section:

~~~cshtml
@page
@model IndexModel
@{
    ViewData["Title"] = "Home";
}

<h1>Welcome</h1>

@section Scripts {
    <script src="~/js/home.js"></script>
}
~~~

Use a layout for site-wide structure. Use partial views for repeated pieces of presentation such as a compact card or navigation item. Do not use a layout as a place to hide complex application logic.

## Use partial views for repeated markup

A partial view is a `.cshtml` file containing a reusable portion of markup. For example, `_TaskCard.cshtml` can render one task:

~~~cshtml
@model TaskViewModel
<article class="task-card">
    <h2>@Model.Title</h2>
    <p>@(Model.IsComplete ? "Completed" : "In progress")</p>
</article>
~~~

A page can render it for each task:

~~~cshtml
@foreach (var task in Model.Tasks)
{
    <partial name="_TaskCard" model="task" />
}
~~~

The view model clarifies the partial's input. If the partial needs many unrelated values, consider creating a dedicated view model rather than relying on hidden shared state.

## Avoid common Razor mistakes

- **A value appears as literal text:** check whether the expression begins with `@`.
- **Razor parses text as C#:** add parentheses or use an explicit code block where needed.
- **A section is missing:** confirm the layout renders the section and that its required setting is correct.
- **A partial cannot be found:** check its name and standard search locations such as the current view folder or shared folder.
- **Untrusted HTML executes:** remove raw HTML output and render the value through normal Razor encoding.
- **The view is doing too much:** move data access and business rules out of the view.

## Exercises with answers

1. **What does `@Model.Name` do?**
   Answer: It evaluates the C# property and writes its value into the rendered HTML with standard encoding.

2. **Where does a Razor Page's main content appear in a layout?**
   Answer: At the layout's `@RenderBody()` call.

3. **Should a view make a database query directly?**
   Answer: No. Prepare the data in the page model, controller, or a service.

4. **What is a partial view useful for?**
   Answer: Reusing a small portion of presentation markup with a clear input model.

5. **Why is `Html.Raw` risky for user-provided text?**
   Answer: It bypasses normal HTML encoding and can let untrusted text become executable markup.

6. **What should the layout do with an optional named section?**
   Answer: Render it with a matching section name and mark it optional when pages do not all provide it.

7. **What does `@foreach` do in a view?**
   Answer: It iterates over a collection and renders the markup in the loop for each item.

## Solved coding challenge: render a study list

Given a page model with `Title` and a collection named `Lessons`, show an empty message when no lessons exist. Otherwise, render each lesson's title and completion state. Keep markup encoded by using normal Razor expressions.

~~~cshtml
@page
@model StudyPlanModel
@{
    ViewData["Title"] = Model.Title;
}

<h1>@Model.Title</h1>

@if (Model.Lessons.Count == 0)
{
    <p>No lessons have been added yet.</p>
}
else
{
    <ol>
    @foreach (var lesson in Model.Lessons)
    {
        <li>
            <span>@lesson.Title</span>
            <strong>@(lesson.IsComplete ? "Complete" : "Not complete")</strong>
        </li>
    }
    </ol>
}
~~~

**Why this is a solution:** the page handles both empty and populated states, writes values through normal Razor encoding, and keeps the view limited to presentation logic.

## Chapter recap

- Razor evaluates server-side C# inside `.cshtml` files and renders HTML.
- Use expressions, code blocks, conditions, and loops to present prepared data.
- Layouts provide shared page structure, while partial views reuse smaller markup.
- Keep complex logic and data access out of views.
- Render untrusted values normally so Razor can encode them.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
