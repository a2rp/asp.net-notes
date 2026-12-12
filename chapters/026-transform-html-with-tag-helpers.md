# Chapter 026 - Transform HTML with Tag Helpers

Tag Helpers let Razor work with HTML elements using server-side attributes. They can generate links, forms, labels, inputs, validation messages, and asset paths using MVC or Razor Pages information. The result sent to the browser is regular HTML.

Tag Helpers keep markup close to familiar HTML while making routes and model properties explicit. They are especially useful when routes change, forms need antiforgery protection, or inputs should connect to validation rules.

## Enable tag helpers

A common `_ViewImports.cshtml` file enables the built-in MVC tag helpers:

~~~cshtml
@using MyApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
~~~

Place it under `Views` for MVC views or under `Pages` for Razor Pages. The setting applies to that folder and its descendants. If a helper seems to be ignored, check that the file is in scope and that the correct namespace or helper assembly is enabled.

## Generate links from routes

An MVC link can identify a controller, action, and route values:

~~~cshtml
<a asp-controller="Books" asp-action="Details" asp-route-id="@Model.Id">
    @Model.Title
</a>
~~~

A Razor Pages link can identify a page and its route data:

~~~cshtml
<a asp-page="/Books/Details" asp-route-id="@Model.Id">View book</a>
~~~

The route helper generates the final `href`. This is safer to maintain than repeating a route string in many views. It does not automatically authorize the destination. The target action or page must still verify the caller's access.

A link to a named route can use `asp-route` when the app defines one. Route values should be encoded by the framework, but user-controlled destinations still need validation to avoid unsafe redirects or links.

## Generate forms, labels, and inputs

A form tag helper can generate its action and antiforgery token:

~~~cshtml
<form asp-controller="Books" asp-action="Create" method="post">
    <label asp-for="Title"></label>
    <input asp-for="Title" />
    <span asp-validation-for="Title"></span>
    <button type="submit">Save</button>
</form>
~~~

`asp-for` uses the model expression to generate matching `name`, `id`, and related attributes. `asp-validation-for` displays a validation message for that field. `asp-validation-summary` can show a group of errors:

~~~cshtml
<div asp-validation-summary="ModelOnly"></div>
~~~

For MVC, a form that posts to an action marked `[ValidateAntiForgeryToken]` should include a token. The Form Tag Helper generates the hidden token for a POST form. The server validates it to help prevent cross-site request forgery.

Use the correct input type and accessible label. The tag helper generates markup from the model metadata, but the application still needs server-side validation.

## Use select lists and checkboxes

A dropdown can bind to a selected value and receive options from the view model:

~~~cshtml
<label asp-for="CategoryId"></label>
<select asp-for="CategoryId" asp-items="Model.CategoryOptions">
    <option value="">Choose a category</option>
</select>
<span asp-validation-for="CategoryId"></span>
~~~

The model can provide `IEnumerable<SelectListItem>` through a property. Refill the options whenever a form is returned after invalid input, otherwise the dropdown may have no choices.

A checkbox binds to a boolean property:

~~~cshtml
<label>
    <input asp-for="IsPublished" />
    Publish this course
</label>
~~~

Check the server-side binding and validation behavior when handling optional controls. Do not assume a field is valid because the browser rendered it.

## Resolve static asset paths

The URL Resolution Tag Helper can add a version query value to static assets so a changed file is less likely to be hidden by a browser cache:

~~~cshtml
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true">
<script src="~/js/site.js" asp-append-version="true"></script>
~~~

The `~/` prefix is resolved against the application's path base. The generated asset URL may contain a content version. This is a cache-busting technique, not a replacement for a sensible caching policy.

## Build a form with a view model

A controller can provide the options and handle validation:

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;

public sealed class CreateBookInput
{
    [Required, StringLength(100, MinimumLength = 2)]
    public string Title { get; set; } = "";

    [Range(1, int.MaxValue)]
    public int CategoryId { get; set; }

    public IEnumerable<SelectListItem> CategoryOptions { get; set; } = [];
}

public sealed class BooksController : Controller
{
    [HttpGet]
    public IActionResult Create()
    {
        return View(new CreateBookInput
        {
            CategoryOptions = GetCategories()
        });
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Create(CreateBookInput input)
    {
        if (!ModelState.IsValid)
        {
            input.CategoryOptions = GetCategories();
            return View(input);
        }

        // Save through an application service, then redirect.
        return RedirectToAction(nameof(Index));
    }

    public IActionResult Index() => View();

    private static IEnumerable<SelectListItem> GetCategories() =>
    [
        new("Fiction", "1"),
        new("Learning", "2")
    ];
}
~~~

The view uses `asp-for` and `asp-items` to connect the input model to HTML. When validation fails, the controller repopulates `CategoryOptions` before returning the view. In a real app, categories should come from a service and the submitted category id should be checked against allowed choices.

## Create a small custom tag helper

Custom tag helpers can centralize repeated rendering behavior. Use them only when they make markup clearer than a normal partial or component.

~~~csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

[HtmlTargetElement("status-label", Attributes = "is-complete")]
public sealed class StatusLabelTagHelper : TagHelper
{
    public bool IsComplete { get; set; }

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "span";
        output.Attributes.SetAttribute("class", IsComplete ? "status status-done" : "status status-open");
        output.Content.SetContent(IsComplete ? "Complete" : "Open");
    }
}
~~~

Register the tag helper in `_ViewImports.cshtml` using the namespace containing the helper:

~~~cshtml
@addTagHelper *, MyApp
~~~

Then use it in a view:

~~~cshtml
<status-label is-complete="@Model.IsComplete"></status-label>
~~~

`SetContent` encodes text. If a custom helper inserts HTML, take special care to build it safely. A helper should have one clear purpose and should not hide database or authorization work.

## Exercises with answers

1. **Where are common built-in MVC tag helpers enabled?**
   Answer: In a `_ViewImports.cshtml` file using `@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers`.

2. **What does `asp-for="Title"` connect?**
   Answer: The HTML control to the `Title` property in the current model.

3. **Why use `asp-controller` and `asp-action`?**
   Answer: They generate a URL from routing metadata, reducing repeated hard-coded paths.

4. **What does the Form Tag Helper add for a POST form?**
   Answer: It can generate an antiforgery token, which the server validates.

5. **Why repopulate a dropdown list when returning an invalid form?**
   Answer: The original options are not automatically reconstructed from the posted selected value.

6. **What is `asp-append-version` used for?**
   Answer: It adds a content-based version to a static asset URL to help browsers fetch changed files.

7. **Should a custom tag helper perform database access?**
   Answer: No. Keep helpers focused on transforming markup.

## Solved coding challenge: display a conditional status

Create a tag helper that renders `Available` or `Unavailable` with a matching class and encodes the text.

~~~csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

[HtmlTargetElement("availability", Attributes = "is-available")]
public sealed class AvailabilityTagHelper : TagHelper
{
    public bool IsAvailable { get; set; }

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "span";
        output.Attributes.SetAttribute(
            "class",
            IsAvailable ? "availability availability-yes" : "availability availability-no");
        output.Content.SetContent(IsAvailable ? "Available" : "Unavailable");
    }
}
~~~

Enable the helper's assembly in `_ViewImports.cshtml` and use `<availability is-available="@Model.IsAvailable"></availability>` in a view. `SetContent` treats the label as text, not raw HTML.

**Why this is a solution:** it reads a boolean attribute, creates a semantic span with a state-specific class, and uses the safe content API to render the label.

## Chapter recap

- Tag Helpers connect HTML markup to routes, models, validation, and assets.
- Use route helpers rather than copying URL strings throughout views.
- Use form helpers with server validation and antiforgery checks.
- Keep custom tag helpers focused on markup transformation.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
