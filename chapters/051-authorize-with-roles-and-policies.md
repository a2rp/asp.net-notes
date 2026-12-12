# Chapter 051 - Authorize with Roles and Policies

Roles and policies let an ASP.NET Core application express permissions beyond simply being signed in. A role groups users, such as `Administrator` or `Instructor`. A policy describes a rule, such as requiring a specific permission claim or satisfying a custom requirement.

Roles can be useful for broad job categories, but not every permission should become a role. Policies provide a reusable way to express rules, and resource-based authorization can check facts about a specific record.

## Require a role

A controller or action can require one role or a set of roles:

~~~csharp
[Authorize(Roles = "Administrator")]
public sealed class AdminController : Controller
{
    public IActionResult Index() => View();
}
~~~

For a single action, place the attribute on the action. Multiple role names in one attribute usually mean the user can satisfy any listed role. Combining separate authorization requirements can require all of them, so understand the attribute behavior before stacking rules.

A Minimal API can require a role:

~~~csharp
app.MapDelete("/api/courses/{id:int}", DeleteCourse)
    .RequireAuthorization(policy => policy.RequireRole("Administrator"));
~~~

Roles must be issued by a trusted identity system. A client must not be allowed to submit a role name and thereby grant itself privileges. Use Identity role services or a validated external identity provider.

## Enable Identity roles

If the app uses ASP.NET Core Identity, add role support when registering Identity:

~~~csharp
builder.Services.AddDefaultIdentity<ApplicationUser>()
    .AddRoles<IdentityRole>()
    .AddEntityFrameworkStores<ApplicationDbContext>();
~~~

The exact Identity registration depends on the app template and UI packages. Add role support before relying on role checks. Roles are stored and managed through the trusted account system, and a database migration may be required for the Identity schema.

Create or assign roles through an administrative process. Do not expose an endpoint that lets any user assign roles to themselves or others.

## Define a named policy

A policy is registered in authorization services and applied by name:

~~~csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CourseManage", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("permission", "courses.manage"));
});
~~~

Apply it to a controller or endpoint:

~~~csharp
[Authorize(Policy = "CourseManage")]
[HttpPost]
public IActionResult Create(CreateCourseRequest input)
{
    return Ok();
}
~~~

A policy can require authentication, a role, a claim, or a combination. Policies give code and configuration a clear name, such as `CourseManage`, instead of repeating claim strings throughout controllers.

A policy's requirements are usually combined with AND logic: every configured requirement must succeed. When a rule has alternatives, express that deliberately within a requirement or create separate policies with clear names.

## Check access to a specific resource

A role such as `Instructor` does not necessarily mean the person may edit every course. The app must compare the current identity with the selected resource or evaluate a resource-based rule.

~~~csharp
var course = await courseService.GetAsync(id, cancellationToken);
if (course is null)
{
    return NotFound();
}

var result = await authorization.AuthorizeAsync(User, course, "CourseEdit");
if (!result.Succeeded)
{
    return Forbid();
}

return View(course);
~~~

Resource authorization happens after the resource is loaded because the decision depends on that object. For a resource that must not be disclosed to unauthorized users, the application may return 404 instead of 403 according to its policy.

## Create a custom requirement and handler

A custom requirement captures a rule. A handler evaluates it:

~~~csharp
using Microsoft.AspNetCore.Authorization;

public sealed class CourseOwnerRequirement : IAuthorizationRequirement
{
}

public sealed class CourseOwnerHandler : AuthorizationHandler<CourseOwnerRequirement, Course>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        CourseOwnerRequirement requirement,
        Course resource)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (userId is not null && resource.OwnerUserId == userId)
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
~~~

Register the handler and policy:

~~~csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CourseEdit", policy =>
        policy.Requirements.Add(new CourseOwnerRequirement()));
});
builder.Services.AddScoped<IAuthorizationHandler, CourseOwnerHandler>();
~~~

The `Course` type in this example has an `OwnerUserId` property. The handler compares it with a claim from the authenticated principal. Do not accept the owner id from the request body as the source of truth.

A handler can be asynchronous when it needs to call a service, but avoid doing expensive remote work unnecessarily. Keep rules focused and test success, failure, and missing-identity cases.

## Combine role and policy rules

A policy can require both role and claim:

~~~csharp
options.AddPolicy("CoursePublish", policy =>
    policy.RequireAuthenticatedUser()
          .RequireRole("Editor")
          .RequireClaim("permission", "courses.publish"));
~~~

This means a user must be authenticated, have the `Editor` role, and hold the named permission claim. Use a policy name that reflects the operation, not an implementation detail.

Review policy changes carefully. A global authorization convention or fallback policy can protect many endpoints, but any anonymous override should be intentional and tested.

## Test authorization decisions

Test both authorized and unauthorized paths. Include users with no identity, users in the wrong role, users with only part of the required claims, and resource owners versus non-owners. Also test that the endpoint does not leak private resource data before authorization.

A unit test of a policy handler does not prove that middleware is configured on the route. Add integration tests that send HTTP requests through the application's authorization pipeline.

## Exercises with answers

1. **What is a role used for?**
   Answer: Grouping users under a broad membership label such as `Administrator` or `Instructor`.

2. **What is a policy used for?**
   Answer: Defining a named, reusable set of authorization requirements.

3. **Should a request body be allowed to assign the caller an Administrator role?**
   Answer: No. Role assignment must be controlled by a trusted administrative process.

4. **When is resource-based authorization needed?**
   Answer: When permission depends on the specific resource, such as whether the user owns a course.

5. **Why must the resource often be loaded before authorization?**
   Answer: The policy decision depends on properties of that resource.

6. **If a policy has both a role and a claim requirement, what is normally required?**
   Answer: Both requirements must succeed.

7. **Why add integration tests for authorization?**
   Answer: They verify that the route, middleware, authentication, and policy work together.

## Solved coding challenge: authorize course editing by owner

Create a requirement and handler that permits editing only when the authenticated user id matches the course owner id.

~~~csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;

public sealed class EditOwnCourseRequirement : IAuthorizationRequirement { }

public sealed class EditOwnCourseHandler
    : AuthorizationHandler<EditOwnCourseRequirement, Course>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        EditOwnCourseRequirement requirement,
        Course course)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (userId is not null && userId == course.OwnerUserId)
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}

// Registration:
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EditOwnCourse", policy =>
        policy.Requirements.Add(new EditOwnCourseRequirement()));
});
builder.Services.AddScoped<IAuthorizationHandler, EditOwnCourseHandler>();
~~~

An endpoint loads the course, calls `IAuthorizationService.AuthorizeAsync(User, course, "EditOwnCourse")`, and continues only when the result succeeds. Otherwise it returns the application's chosen forbidden or not-found response.

**Why this is a solution:** it uses the validated name-identifier claim and the server-loaded course owner value. The caller cannot grant itself access by changing an input field.

## Chapter recap

- Roles describe broad membership; policies express named requirements.
- Resource-based authorization checks permissions against a particular loaded object.
- Trust roles and claims only when they come from a validated identity source.
- Test unauthorized as well as authorized cases through the full HTTP pipeline.
- Do not expose protected data before completing authorization.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
