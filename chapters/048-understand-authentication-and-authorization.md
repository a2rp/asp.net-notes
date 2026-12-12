# Chapter 048 - Understand Authentication and Authorization

Authentication and authorization answer different questions. Authentication asks, "Who is making this request?" Authorization asks, "Is this identity allowed to perform this action on this resource?" A secure application needs both when access is restricted.

Authentication does not automatically protect every route. The application must require authorization on endpoints or configure a policy that applies by default. Public pages should be intentionally marked as public.

## Authentication creates a user identity

ASP.NET Core authentication handlers process credentials through configured schemes. Common approaches include:

- Cookies for browser applications that sign users in and keep a protected session.
- Bearer tokens for APIs where a client sends a token on each request.
- External identity providers for delegated sign-in.

A successfully authenticated request has a `ClaimsPrincipal` representing the user. Claims are facts about the identity, such as a subject identifier, name, or role. Treat claims as trusted only when produced by a validated authentication scheme.

Do not build your own password protocol or token validation flow. Use established framework components or a trusted identity provider, and follow the scheme's configuration requirements.

## Authorization checks permissions

Authorization can check whether a user is authenticated, belongs to a role, has a claim, or satisfies a custom policy. It can also evaluate resource-specific rules, such as whether the current user owns the document being edited.

Authentication alone is not enough. Two users can both be signed in while only one may access a particular record. Always check authorization for the resource, not merely the route.

## Configure middleware in the correct order

A common setup registers authentication and authorization services, then adds the middleware after routing and before endpoint execution:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication();
builder.Services.AddAuthorization();
builder.Services.AddControllers();

var app = builder.Build();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
~~~

A real app must configure a concrete authentication scheme, such as cookies or bearer tokens. Calling `AddAuthentication()` without a configured scheme is not a complete sign-in system. Authentication middleware must run before authorization so the user identity is available to authorization checks.

For many WebApplication configurations, routing is added implicitly by endpoint mapping. Writing the order explicitly is useful for learning and for understanding where endpoint metadata is read.

## Require a signed-in user

Controller APIs can apply `[Authorize]` at a controller or action:

~~~csharp
[Authorize]
[ApiController]
[Route("api/profile")]
public sealed class ProfileController : ControllerBase
{
    [HttpGet("me")]
    public IActionResult Me() => Ok(new { name = User.Identity?.Name });

    [AllowAnonymous]
    [HttpGet("status")]
    public IActionResult Status() => Ok(new { service = "available" });
}
~~~

The controller requires an authenticated user except for the action marked `[AllowAnonymous]`. Use this carefully. A broad anonymous override can expose data if copied to the wrong action.

Minimal APIs can require authorization on one route or a group:

~~~csharp
app.MapGet("/api/account", (ClaimsPrincipal user) =>
    Results.Ok(new { name = user.Identity?.Name }))
    .RequireAuthorization();

var privateApi = app.MapGroup("/api/private").RequireAuthorization();
~~~

The authentication scheme still needs to be configured. A route that requires authorization without a valid handler will not authenticate a caller.

## Understand challenge and forbid

When a caller is not authenticated, the authorization system challenges the request. For a bearer API this commonly becomes a 401 response. For a cookie browser app, it may redirect to a sign-in page.

When a caller is authenticated but lacks permission, authorization forbids the request. APIs commonly return 403. Cookies may redirect to an access-denied page.

Clients should not infer too much from error details. A system may choose to return 404 for a private resource to avoid revealing that it exists. Apply such policies consistently.

## Use claims, roles, and policies

Claims describe properties of a user. Roles are a common claim-based grouping. Policies define reusable rules. A policy can require a claim or combine several requirements:

~~~csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanManageCourses", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("permission", "courses.manage"));
});
~~~

Apply the policy to a controller action:

~~~csharp
[Authorize(Policy = "CanManageCourses")]
[HttpPost]
public IActionResult Create(CreateCourseRequest input)
{
    return Ok();
}
~~~

Or apply it to a Minimal API endpoint with `.RequireAuthorization("CanManageCourses")`. Use policies for application permissions that are clearer than scattered checks of claim strings.

Roles can be useful for broad group membership, but do not make every permission a role. Fine-grained application permissions often deserve named policies or a resource-based authorization handler.

## Authorize a specific resource

A user might be allowed to edit their own profile but not another user's profile. Load the resource, then evaluate a policy or explicit ownership rule before returning or changing it:

~~~csharp
var profile = await profiles.GetAsync(id, cancellationToken);
if (profile is null)
{
    return Results.NotFound();
}

if (profile.OwnerId != userId && !isAdministrator)
{
    return Results.Forbid();
}

return Results.Ok(new ProfileResponse(profile.Id, profile.DisplayName));
~~~

The `userId` must come from the authenticated identity, not a query or request body. A robust application can use an authorization service and resource-specific requirement to centralize this rule.

## Protect defaults and mark public endpoints

For an application where most routes are private, a fallback policy can require an authenticated user by default. Then explicitly mark public endpoints with `[AllowAnonymous]` or configure endpoint metadata intentionally. This reduces the chance of forgetting protection on a new route.

Do not apply a private fallback without testing sign-in, health, static asset, and public API behavior. Public resources should be deliberately included or excluded based on the application design.

## Exercises with answers

1. **What is authentication?**
   Answer: Establishing the identity associated with a request.

2. **What is authorization?**
   Answer: Deciding whether that identity may perform an action or access a resource.

3. **Does configuring authentication automatically protect every endpoint?**
   Answer: No. Endpoints need authorization metadata or a default policy.

4. **What is a common API response when the user is not authenticated?**
   Answer: 401 Unauthorized.

5. **What is a common response when the user is authenticated but lacks permission?**
   Answer: 403 Forbidden.

6. **Where should a resource owner id come from for an authorization check?**
   Answer: The authenticated identity or trusted application state, not untrusted client input.

7. **Why use a named authorization policy?**
   Answer: It centralizes a reusable permission rule and gives it a meaningful name.

## Solved coding challenge: protect a member endpoint

Register a policy requiring a `member.read` permission claim. Protect a route group with that policy and leave a health endpoint public.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(/* configure a concrete scheme */);
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("MemberRead", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("permission", "member.read"));
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/health", () => Results.Ok(new { status = "ok" }));
app.MapGroup("/api/members")
    .RequireAuthorization("MemberRead")
    .MapGet("/{id:int}", (int id) => Results.Ok(new { id }));

app.Run();
~~~

The comment marks a required setup step: select and configure the real cookie or bearer authentication scheme appropriate for the application. The health route is intentionally public. The member route requires an authenticated identity with the named permission claim.

**Why this is a solution:** authentication establishes identity, the named policy enforces a specific permission, and the public health endpoint is explicit. The example does not pretend that an unconfigured authentication service can validate credentials.

## Chapter recap

- Authentication establishes who is calling; authorization decides what they may do.
- Register a concrete authentication scheme and run authentication before authorization.
- Protect endpoints explicitly or use a carefully tested fallback policy.
- Use policies for reusable permissions and resource checks for ownership rules.
- Never trust a client-submitted identity value for authorization.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
