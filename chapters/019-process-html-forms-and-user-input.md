# Chapter 019 - Process HTML Forms and User Input

HTML forms let a person send structured information to a server. A form can search a catalog, submit a sign-in attempt, or create a new record. In ASP.NET Core, a form submission reaches an endpoint, its fields are bound to parameters or a model, and the application validates and processes the result.

## Choose GET or POST

Use `GET` for a read-only search when the values can safely appear in the URL. A search such as `/products?term=lamp&page=2` can be bookmarked and shared. GET requests should not change stored data.

Use `POST` when a form changes data or submits private or larger input. A POST body does not appear in the address bar, but it is not automatically encrypted. Use HTTPS for transport security and never put passwords or private tokens in a query string.

A form has an `action`, which identifies where the browser sends it, and a `method`, such as `get` or `post`. Each named control contributes a key-value pair to the submission. Controls without a `name` are not submitted.

~~~html
<form action="/search" method="get">
  <label for="term">Search products</label>
  <input id="term" name="term" type="search" value="lamp">
  <button type="submit">Search</button>
</form>
~~~

The browser requests `/search?term=lamp`. The label connects visible text to the input, and the `name` determines the submitted key.

## Read a search form in a Minimal API

A GET endpoint can bind a query value directly:

~~~csharp
app.MapGet("/search", (string? term) =>
{
    var query = term?.Trim();
    if (string.IsNullOrWhiteSpace(query))
    {
        return Results.Ok(new { message = "Enter a search term.", results = Array.Empty<string>() });
    }

    var matches = new[] { "Desk lamp", "Reading lamp", "Floor light" }
        .Where(item => item.Contains(query, StringComparison.OrdinalIgnoreCase))
        .ToArray();

    return Results.Ok(new { query, results = matches });
});
~~~

For `/search?term=desk`, the framework binds `term` to the parameter. The example uses sample data and in-memory filtering. A production search should consider paging, query limits, and the data store's search capabilities.

## Create a Razor Pages form

Razor Pages is useful for page-oriented applications. A page typically has a `.cshtml` file and a matching `PageModel` class. The form uses tag helpers to generate a post to the current page, and the page handler receives the submitted model.

`Pages/Feedback.cshtml`:

~~~cshtml
@page
@model FeedbackModel

<h1>Send feedback</h1>

<form method="post">
    <div asp-validation-summary="ModelOnly"></div>

    <label asp-for="Input.Name"></label>
    <input asp-for="Input.Name" />
    <span asp-validation-for="Input.Name"></span>

    <label asp-for="Input.Message"></label>
    <textarea asp-for="Input.Message"></textarea>
    <span asp-validation-for="Input.Message"></span>

    <button type="submit">Send</button>
</form>
~~~

`Pages/Feedback.cshtml.cs`:

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public sealed class FeedbackModel : PageModel
{
    [BindProperty]
    public FeedbackInput Input { get; set; } = new();

    public string? Confirmation { get; private set; }

    public void OnGet()
    {
    }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        Confirmation = $"Thank you, {Input.Name.Trim()}. Your message was received.";
        return Page();
    }

    public sealed class FeedbackInput
    {
        [Required, StringLength(50, MinimumLength = 2)]
        public string Name { get; set; } = "";

        [Required, StringLength(1000, MinimumLength = 10)]
        public string Message { get; set; } = "";
    }
}
~~~

`[BindProperty]` tells Razor Pages to bind the form values to `Input` for a POST. `ModelState.IsValid` is false when binding or validation fails. Returning `Page()` redisplays the form and its validation messages. A real app should save the feedback through an injected service rather than only creating a confirmation string.

Razor Pages forms include antiforgery protection by default for POST forms when the Form Tag Helper is active. Antiforgery tokens help prevent another site from tricking a user's browser into sending an authenticated form. Do not remove this protection casually.

## Build accessible and useful form controls

Use a visible label, a suitable input type, and clear validation text. For example, `type="email"` asks the browser to provide an email-shaped value, but server-side validation is still required. Browser checks can be bypassed.

~~~html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email" required>
<p id="email-help">We use this address to reply to your question.</p>
~~~

Use `autocomplete` tokens when appropriate. Group related controls with `fieldset` and `legend`. For errors, explain what needs correction and associate the message with the relevant input. Do not rely only on color to communicate an error.

For a checkbox, a checked control is submitted with its value. An unchecked checkbox is usually omitted from the request. Account for this behavior when processing optional flags.

## Validate on the server

Client-side validation can make a form friendlier, but server-side validation is the authority. A caller can send an HTTP request without using the page or browser at all. Check required values, length, allowed values, and rules involving stored data.

Validation should happen before saving. If a title must be unique, a length attribute alone is insufficient. The application must check the existing data and handle a possible conflict safely. Also verify the caller's permissions before using the input.

When redisplaying a form after invalid input, preserve safe user values and show actionable messages. Avoid echoing untrusted text as raw HTML. Razor normally HTML-encodes values rendered through its standard syntax. Do not use `Html.Raw` on user-controlled content.

## Uploads require special care

A file input uses `enctype="multipart/form-data"`:

~~~html
<form method="post" enctype="multipart/form-data">
  <label for="document">Choose a document</label>
  <input id="document" name="document" type="file" accept=".pdf,.txt">
  <button type="submit">Upload</button>
</form>
~~~

The `accept` attribute is a browser hint, not a security boundary. The server must enforce a size limit, check allowed content, generate its own storage name, and store uploads outside the public web root unless public access is intended. Never trust the original filename or extension alone.

## Common form problems

- **The endpoint gets an empty value:** confirm the control has the expected `name` or that the framework's form tag helper is being used.
- **The handler is not selected:** verify the form method, route, and handler name.
- **Validation errors do not appear:** check that model state is tested and that validation summary or field validation elements exist.
- **POST returns an antiforgery error:** use the form tag helper or include the correct token for the request.
- **A checkbox is false unexpectedly:** unchecked checkboxes may not be submitted.
- **The form works only in the browser:** test the server endpoint directly because client-side validation can be bypassed.

## Exercises with answers

1. **A catalog search only reads data and should be bookmarkable. Which method is a natural fit?**
   Answer: `GET`, with search terms in query parameters.

2. **A form creates a new record. Which method should it generally use?**
   Answer: `POST`.

3. **Why does an input need a `name`?**
   Answer: The name becomes the key sent with the field's value.

4. **Is the HTML `required` attribute enough to protect the server?**
   Answer: No. Validate on the server because clients can bypass browser checks.

5. **What does `[BindProperty]` do in a Razor Page?**
   Answer: It binds posted form values to the marked page-model property.

6. **Where should private user uploads normally be stored?**
   Answer: Outside the public web root, unless the design intentionally serves them publicly.

7. **Why should an upload handler replace the supplied filename?**
   Answer: A client-controlled filename can be unsafe, collide with another file, or attempt path manipulation.

## Solved coding challenge: a contact form

Create a Razor Page handler for a contact request. Validate a name and message, display a confirmation on success, and redisplay validation errors on failure.

~~~csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public sealed class ContactModel : PageModel
{
    [BindProperty]
    public ContactInput Input { get; set; } = new();

    public string? ResultMessage { get; private set; }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        ResultMessage = $"Thanks, {Input.Name.Trim()}. Your message is ready for review.";
        return Page();
    }

    public sealed class ContactInput
    {
        [Required, StringLength(60, MinimumLength = 2)]
        public string Name { get; set; } = "";

        [Required, StringLength(1500, MinimumLength = 15)]
        public string Message { get; set; } = "";
    }
}
~~~

The corresponding form begins with `<form method="post">`, contains `asp-for="Input.Name"` and `asp-for="Input.Message"` controls, and includes `asp-validation-for` messages. The Form Tag Helper supplies antiforgery protection. A production handler would pass validated data to an application service for storage or delivery.

**Why this is a solution:** the form posts to the page, its data binds to a dedicated input model, invalid values return to the page with errors, and valid values reach the confirmation path. It does not trust client-side checks.

## Chapter recap

- Use GET for read-only, shareable searches and POST for state-changing form submissions.
- Form control names determine the submitted keys.
- Razor Pages binds values to page-model properties and handlers.
- Validate on the server even when the browser also validates.
- Keep antiforgery protection enabled for browser form posts.
- Treat file uploads and rendered user text as untrusted input.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
