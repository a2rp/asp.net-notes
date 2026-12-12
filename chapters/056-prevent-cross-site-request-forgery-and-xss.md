# Chapter 056 - Prevent Cross-Site Request Forgery and Cross-Site Scripting

Cross-Site Request Forgery, or CSRF, tricks a browser into sending an unwanted request using credentials the browser automatically attaches, such as an authentication cookie. Cross-Site Scripting, or XSS, causes untrusted content to run as script in a user's browser.

They are different problems. Antiforgery tokens and SameSite cookie settings help with CSRF. Context-aware output encoding and safe browser scripting help with XSS. CORS is not a complete defense against either.

## Understand CSRF

A browser may automatically attach a sign-in cookie when it sends a request to the cookie's site. If a user is signed in and visits a malicious page, that page may try to cause a state-changing request to the application. The attacker may not be able to read the response, but the unwanted action could still happen.

CSRF is especially relevant to cookie-authenticated browser applications because cookies are sent automatically. A bearer token explicitly attached by application code has a different threat model, but XSS can steal a token available to scripts. Protect the full client and server design.

## Use antiforgery protection for browser forms

ASP.NET Core MVC and Razor Pages form helpers can generate antiforgery tokens for POST forms. Validate the token on state-changing actions:

~~~cshtml
<form asp-controller="Profile" asp-action="Update" method="post">
    <label asp-for="DisplayName"></label>
    <input asp-for="DisplayName">
    <button type="submit">Save</button>
</form>
~~~

~~~csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Update(ProfileInput input)
{
    if (!ModelState.IsValid)
    {
        return View(input);
    }

    await profileService.UpdateAsync(input);
    return RedirectToAction("Index");
}
~~~

The token proves that the form submission came from a page that received the app's token. Do not remove antiforgery validation from cookie-authenticated state-changing routes without replacing it with an appropriate design.

For MVC apps, a global antiforgery filter can enforce validation for unsafe methods. For APIs using bearer tokens that are not automatically attached by the browser, CSRF risk differs. Do not add antiforgery to every API mechanically, but understand how credentials are transported and whether the browser includes them automatically.

## Use cookie settings as an additional control

Use secure cookies with suitable SameSite behavior:

~~~csharp
options.Cookie.HttpOnly = true;
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
options.Cookie.SameSite = SameSiteMode.Lax;
~~~

SameSite can reduce cross-site cookie sending, but browser behaviors, embedded flows, and cross-site login scenarios vary. It is an additional control and does not replace antiforgery tokens for forms. Keep HTTPS and authorization enabled.

## Understand XSS contexts

Untrusted data can appear in HTML text, an HTML attribute, a URL, CSS, or JavaScript. Each context has different parsing rules. A value that is safe in one context may be dangerous in another.

Razor automatically HTML-encodes values rendered with ordinary syntax:

~~~cshtml
<p>Comment: @Model.Comment</p>
~~~

If `Comment` contains markup characters, they are rendered as text rather than executed HTML. Do not bypass this behavior with `Html.Raw` or an `HtmlString` for user-controlled data.

Avoid inserting untrusted values directly into JavaScript code:

~~~cshtml
<script>
    const message = "@Model.UserText";
</script>
~~~

This can break JavaScript string syntax even if HTML encoding is applied. Prefer placing data in a properly encoded `data-*` attribute or returning JSON from an endpoint and reading it with a safe client-side API. Keep inline script and data channels separate.

## Use safe DOM APIs in browser code

When updating a page with JavaScript, use `textContent` for untrusted plain text:

~~~javascript
const output = document.querySelector("#message");
output.textContent = userProvidedMessage;
~~~

Avoid `innerHTML` with untrusted values because it parses the string as markup. If rich text is required, use a carefully maintained sanitizer and define the allowed elements and attributes. Do not try to sanitize with a few string replacements.

## Protect URLs and attributes

HTML encoding does not make every URL safe. Validate allowed schemes and destinations before creating a link from user-controlled input. Avoid placing untrusted values in event-handler attributes such as `onclick` or in CSS.

Prefer tag helpers and normal Razor expressions for generated markup. Do not build HTML strings by concatenating user input. The application should validate that a resource is allowed before rendering actions that modify it.

## Add defense in depth

- Keep automatic Razor encoding enabled.
- Validate input for the expected business format, but do not treat validation as a substitute for encoding.
- Use an appropriate Content Security Policy after testing it against the app.
- Keep dependencies updated and remove unneeded scripts.
- Protect state-changing actions with authorization and antiforgery controls.
- Avoid inline scripts that embed untrusted data.
- Review HTML emails and other output contexts separately.

Input validation asks whether a value is allowed by the application. Output encoding asks how to safely place that value in a particular browser context. Use both where appropriate.

## Test for CSRF and XSS risks

For CSRF, verify that an unsafe browser form request without a valid token is rejected. Test authenticated cookie requests and all state-changing methods.

For XSS, submit harmless strings containing characters such as `<`, `>`, quotes, and ampersands, then verify the page displays them as text. Test every output location, including attributes and client-side rendering. Never test by running harmful scripts against real users or production systems.

## Exercises with answers

1. **What is the core CSRF risk?**
   Answer: A browser may send an unwanted state-changing request with automatically attached credentials such as cookies.

2. **What does an antiforgery token help prove?**
   Answer: That the browser form submission came from a page that received a token associated with the application.

3. **Does SameSite completely replace antiforgery validation?**
   Answer: No. It is an additional cookie control.

4. **What does Razor do to ordinary `@Model.Comment` output?**
   Answer: It HTML-encodes the value by default.

5. **Why is `innerHTML` risky with user input?**
   Answer: It parses the value as markup and can execute injected content.

6. **Is input validation the same as output encoding?**
   Answer: No. Validation checks whether input is acceptable; encoding makes output safe for a specific context.

7. **Why is CORS not a complete CSRF defense?**
   Answer: CORS controls whether a browser can read a cross-origin response, but some cross-origin requests may still be sent.

## Solved coding challenge: secure a profile update

Create a cookie-authenticated profile update action that requires a signed-in user, validates the form token, checks model state, and renders user text safely.

~~~csharp
[Authorize]
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Update(ProfileInput input)
{
    if (!ModelState.IsValid)
    {
        return View(input);
    }

    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    if (userId is null)
    {
        return Challenge();
    }

    await profileService.UpdateAsync(userId, input.DisplayName, input.Bio);
    return RedirectToAction("Index");
}
~~~

Render the bio in the view with normal Razor syntax, such as `<p>@Model.Bio</p>`, and do not use `Html.Raw`. The service must confirm the authenticated user is editing their own profile.

**Why this is a solution:** it requires authentication, validates the antiforgery token, checks model state, derives identity from trusted claims, and relies on normal Razor output encoding.

## Chapter recap

- CSRF abuses automatically attached browser credentials; XSS runs untrusted script in a user's browser.
- Protect cookie-authenticated state changes with antiforgery validation and suitable cookie settings.
- Keep Razor's normal output encoding and use safe DOM APIs such as `textContent`.
- Validation, output encoding, CSP, authorization, and antiforgery controls address different layers.
- Test the actual forms and output contexts used by the application.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
