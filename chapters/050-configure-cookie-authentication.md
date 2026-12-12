# Chapter 050 - Configure Cookie Authentication

Cookie authentication lets a browser keep an authenticated session between requests. After a user signs in, the server issues a protected authentication cookie. On later requests, the browser sends it and ASP.NET Core validates it to build the current user identity.

Cookie authentication is a mechanism, not an account system. It does not verify passwords or create user accounts by itself. For local accounts, use ASP.NET Core Identity unless there is a clear reason to build a separate account system.

## Register the cookie scheme

Configure a cookie authentication scheme in `Program.cs`:

~~~csharp
using Microsoft.AspNetCore.Authentication.Cookies;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name = "StudyHub.Auth";
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Lax;
        options.LoginPath = "/Account/Login";
        options.AccessDeniedPath = "/Account/Denied";
        options.ExpireTimeSpan = TimeSpan.FromMinutes(30);
        options.SlidingExpiration = true;
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
~~~

The cookie is HTTP-only so browser scripts cannot read it. `SecurePolicy.Always` requires HTTPS. SameSite behavior can reduce some cross-site cookie sending, but it does not replace antiforgery protection for state-changing browser requests.

Choose expiration and renewal behavior based on the application's security needs. Sliding expiration can extend activity-based sessions, so combine it with account security policies and consider an absolute maximum session age.

## Sign in only after verifying credentials

The application must verify credentials before issuing a cookie. Do not compare a submitted password to a plain-text value or create your own password hashing scheme. Use Identity's `SignInManager` for Identity-managed accounts.

For a custom authentication system, the following simplified shape assumes an injected `IAccountVerifier` securely validates the credentials. The verifier is an application boundary, not an implementation example:

~~~csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Login(
    LoginInput input,
    CancellationToken cancellationToken)
{
    var account = await accountVerifier.VerifyAsync(
        input.Email,
        input.Password,
        cancellationToken);

    if (account is null)
    {
        ModelState.AddModelError("", "Sign-in failed.");
        return View(input);
    }

    var claims = new List<Claim>
    {
        new(ClaimTypes.NameIdentifier, account.Id),
        new(ClaimTypes.Name, account.DisplayName)
    };
    var identity = new ClaimsIdentity(
        claims,
        CookieAuthenticationDefaults.AuthenticationScheme);
    var principal = new ClaimsPrincipal(identity);

    await HttpContext.SignInAsync(
        CookieAuthenticationDefaults.AuthenticationScheme,
        principal);

    return RedirectToAction("Index", "Home");
}
~~~

The `IAccountVerifier` must use a secure account store and password verification strategy. For most applications, use `SignInManager` and Identity rather than issuing cookies manually. Use a generic failure message to avoid revealing which email addresses have accounts.

Protect the login form with antiforgery validation. Add rate limits and monitoring to reduce automated guessing. Do not log the submitted password.

## Require an authenticated user

Use authorization metadata on pages, controllers, or endpoints:

~~~csharp
[Authorize]
public sealed class DashboardController : Controller
{
    public IActionResult Index() => View();
}
~~~

After authentication middleware validates the cookie, `HttpContext.User` contains the principal. The `[Authorize]` attribute requires a signed-in user. Apply roles or policies when a broader permission check is needed.

Cookie authentication is primarily for browser sessions. For APIs used by mobile or third-party clients, bearer tokens may be a better fit. Do not assume that a cookie should be copied into non-browser clients without a suitable security design.

## Sign out safely

Sign out clears the authentication cookie for the current browser:

~~~csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Logout()
{
    await HttpContext.SignOutAsync(
        CookieAuthenticationDefaults.AuthenticationScheme);
    return RedirectToAction("Index", "Home");
}
~~~

Use POST for logout rather than a link that changes state on GET. Include antiforgery protection. Clearing the browser cookie ends that browser session, but it may not instantly revoke a copied or stolen cookie unless the application checks a server-side security stamp or revocation state.

## Avoid open redirects

A login page may accept a return destination. Do not redirect to an arbitrary client-provided URL. Use `LocalRedirect` or `Url.IsLocalUrl` to restrict redirects to a local path:

~~~csharp
if (!string.IsNullOrEmpty(returnUrl) && Url.IsLocalUrl(returnUrl))
{
    return LocalRedirect(returnUrl);
}
return RedirectToAction("Index", "Home");
~~~

An open redirect can trick users into following a trusted application's link that sends them to an unexpected site.

## Understand browser and API behavior

Cookie authentication often redirects an unauthenticated browser to the login page. API clients usually expect a 401 or 403 response rather than an HTML login redirect. Configure behavior to match the endpoint type and target framework. Newer ASP.NET Core versions can use API endpoint metadata to avoid redirects for known API endpoints.

Do not treat a redirect response as proof that an API request succeeded. Test the unauthenticated and forbidden behavior of each client-facing endpoint.

## Protect cookie data and sessions

ASP.NET Core protects authentication ticket data with Data Protection. In a multi-instance deployment, configure a shared and protected Data Protection key ring so instances can validate the same cookies. Protect the key store and rotate keys according to the deployment requirements.

Keep cookie claims small. Do not put secrets or unnecessary personal data in the ticket. Large cookies increase request size and may be sent with every request to the matching domain. For permission changes or account disablement, consider security-stamp validation or another revocation strategy.

## Exercises with answers

1. **Does cookie authentication verify the submitted password by itself?**
   Answer: No. It issues and validates authentication tickets, while an account system or verifier must validate credentials.

2. **Why should an authentication cookie be HTTP-only?**
   Answer: It prevents browser scripts from reading the cookie directly.

3. **Why set the cookie's secure policy to require HTTPS?**
   Answer: To prevent the browser from sending it over an unencrypted connection.

4. **Does SameSite remove the need for antiforgery protection?**
   Answer: No. Use antiforgery protection for state-changing browser form requests.

5. **Why should logout use POST?**
   Answer: Logging out changes state, so it should not be triggered by an ordinary link or GET request.

6. **What is an open redirect?**
   Answer: A redirect that allows a caller to send a user to an arbitrary external destination.

7. **What needs configuration when cookie authentication runs on several app instances?**
   Answer: A shared, protected Data Protection key ring so each instance can validate the same protected ticket.

## Solved coding challenge: secure a browser dashboard

Configure cookie authentication with a 20-minute idle window, protect the dashboard, and add an antiforgery-protected POST logout action.

~~~csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name = "StudyHub.Auth";
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Lax;
        options.ExpireTimeSpan = TimeSpan.FromMinutes(20);
        options.SlidingExpiration = true;
    });
builder.Services.AddAuthorization();

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

[Authorize]
public sealed class DashboardController : Controller
{
    [HttpGet]
    public IActionResult Index() => View();

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Logout()
    {
        await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
        return RedirectToAction("Index", "Home");
    }
}
~~~

The login action is intentionally not shown as a password implementation. It must verify the user's credentials through Identity or a secure account service before calling `SignInAsync`.

**Why this is a solution:** the cookie is protected for browser use, dashboard access is required, and logout is a validated POST operation.

## Chapter recap

- Cookie authentication maintains browser sign-in state through a protected ticket.
- It does not manage accounts or verify passwords by itself.
- Require HTTPS, HTTP-only cookies, appropriate expiration, authorization, and antiforgery checks.
- Restrict return destinations and plan for logout and revocation behavior.
- Share Data Protection keys safely in multi-instance deployments.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
