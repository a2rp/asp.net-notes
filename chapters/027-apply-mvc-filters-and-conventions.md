# Chapter 027 - Apply MVC Filters and Conventions

MVC filters let code run at specific points around controller actions. They are useful for behavior that applies to many MVC actions, such as a consistent response rule or a small cross-cutting concern. Routing and middleware run around the MVC endpoint, while filters run inside the MVC action pipeline.

Do not add a filter simply to avoid writing a line of code. Authentication, authorization, exception handling, logging, and request-wide behavior may belong in middleware or dedicated ASP.NET Core services instead. Choose the extension point that matches when the behavior needs to run.

## Understand the MVC filter stages

MVC filters include several categories:

- **Authorization filters** run early and can prevent the action from running. Prefer the authorization framework and policies for access control.
- **Resource filters** run around most of the rest of the MVC pipeline. They can short-circuit before model binding or wrap later processing.
- **Action filters** run before and after an action method.
- **Exception filters** handle exceptions from MVC action execution and filters, but they do not cover every exception in the whole application pipeline.
- **Result filters** run around execution of an MVC action result, such as a view result.

The stages have different responsibilities. A filter should not be used to bypass the standard authorization mechanisms or to hide broad exception failures.

## Create an action filter attribute

An action filter can inspect or change action execution context. This example adds a response header to MVC actions:

~~~csharp
using Microsoft.AspNetCore.Mvc.Filters;

public sealed class AddFeatureHeaderAttribute : ActionFilterAttribute
{
    public override void OnActionExecuted(ActionExecutedContext context)
    {
        context.HttpContext.Response.Headers["X-Feature"] = "catalog";
        base.OnActionExecuted(context);
    }
}
~~~

Apply it to one action or controller:

~~~csharp
[AddFeatureHeader]
public IActionResult Index()
{
    return View();
}
~~~

An action filter that changes a response must account for short-circuited results and failures. Keep behavior deterministic and avoid putting secrets or sensitive data in response headers.

For asynchronous work, implement `IAsyncActionFilter` or override the asynchronous method:

~~~csharp
using Microsoft.AspNetCore.Mvc.Filters;

public sealed class TimingActionFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        var started = System.Diagnostics.Stopwatch.StartNew();
        var executed = await next();
        started.Stop();

        context.HttpContext.Response.Headers["X-Action-Time-Ms"] =
            started.ElapsedMilliseconds.ToString();
    }
}
~~~

Treat sample timing headers as diagnostic examples, not as a production monitoring strategy. Prefer structured logging and metrics for real observability, and do not let diagnostic code expose sensitive details.

## Register a filter through dependency injection

If a filter needs a service, register it with dependency injection instead of constructing it manually in an attribute:

~~~csharp
builder.Services.AddScoped<AuditActionFilter>();
builder.Services.AddControllersWithViews(options =>
{
    options.Filters.AddService<AuditActionFilter>();
});
~~~

~~~csharp
using Microsoft.AspNetCore.Mvc.Filters;

public sealed class AuditActionFilter : IAsyncActionFilter
{
    private readonly ILogger<AuditActionFilter> _logger;

    public AuditActionFilter(ILogger<AuditActionFilter> logger)
    {
        _logger = logger;
    }

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        _logger.LogInformation("Starting MVC action {ActionName}", context.ActionDescriptor.DisplayName);
        await next();
    }
}
~~~

A global filter applies broadly, so review its behavior carefully. A filter that writes to a database on every request can add cost and can fail many otherwise unrelated pages. Use the appropriate service lifetime and do not inject a scoped service into a longer-lived filter.

A filter can also be applied to an individual action using a service filter attribute, or to a controller. Global registration is convenient for truly universal MVC behavior. Keep scope as narrow as possible.

## Short-circuit an action carefully

An action filter can set `context.Result` before calling the action delegate. This stops the action from executing:

~~~csharp
public sealed class RequireQueryFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.HttpContext.Request.Query.ContainsKey("source"))
        {
            context.Result = new BadRequestObjectResult(new
            {
                error = "The source query value is required."
            });
        }
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
    }
}
~~~

This is only an example of short-circuiting. A required business input usually belongs in an action request model or a validator. Use an authorization policy for permission checks. Filters work best when their behavior is genuinely cross-cutting across a set of MVC actions.

## Understand MVC conventions

Conventions let an application customize MVC behavior consistently. MVC conventions can inspect or modify application model structures such as controllers, actions, and route metadata during application setup.

For example, an application model convention can add a route prefix to selected controllers. Conventions are more advanced than explicit route attributes and can make routes less obvious. Prefer attributes for a small project unless a consistent rule truly needs centralization.

A simpler route declaration is often easier to understand:

~~~csharp
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    [HttpGet]
    public IActionResult List() => Ok(Array.Empty<string>());
}
~~~

If a convention changes this route behind the scenes, document the rule and test the generated route table. Do not apply conventions whose behavior cannot be explained to the team.

## Filters versus middleware

Middleware wraps the whole HTTP request pipeline. It can run for requests that do not reach MVC, including static files and other endpoints depending on its position. MVC filters run only for MVC actions and results.

Use middleware for request-wide tasks such as exception handling, correlation ids, or general response headers. Use MVC filters for behaviors tied to MVC action execution or result rendering. Use authorization services and attributes for access control. Use endpoint filters for Minimal API endpoints.

## Common filter mistakes

- **Using filters for all error handling:** exception filters do not cover every error in the application. Configure application-level exception handling middleware as well.
- **Doing slow I/O in a filter:** this adds latency to every affected action. Keep filters small and asynchronous.
- **Using a filter instead of authorization:** use policies, roles, and authorization handlers.
- **Registering a dependency-heavy filter as a singleton:** scoped dependencies must not be captured by a singleton.
- **Adding a broad global filter for one action:** apply the filter at the narrowest useful scope.
- **Changing route behavior invisibly:** conventions should be rare, documented, and tested.

## Exercises with answers

1. **Do MVC action filters run for static file requests that never reach MVC?**
   Answer: No. They run inside the MVC action pipeline.

2. **Which layer is generally suitable for application-wide request correlation behavior?**
   Answer: Middleware.

3. **Which mechanism should normally decide whether a user may access an action?**
   Answer: ASP.NET Core authorization policies and related authorization mechanisms.

4. **What does setting `context.Result` before calling the action delegate do?**
   Answer: It short-circuits the MVC action so the action method is not executed.

5. **Why use dependency injection to register a filter that needs a logger?**
   Answer: The framework can provide the logger and other registered services with correct lifetimes.

6. **Do exception filters catch every exception from the entire application?**
   Answer: No. They cover MVC-related execution scopes; use application-level exception handling middleware for broader handling.

7. **When is a global filter appropriate?**
   Answer: When the behavior truly applies to all or nearly all MVC actions and its impact is understood.

## Solved coding challenge: add a safe action timing log

Create an asynchronous action filter that measures how long an MVC action takes and logs the action name and elapsed milliseconds. Do not expose exception details to the response.

~~~csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc.Filters;

public sealed class ActionDurationLogFilter : IAsyncActionFilter
{
    private readonly ILogger<ActionDurationLogFilter> _logger;

    public ActionDurationLogFilter(ILogger<ActionDurationLogFilter> logger)
    {
        _logger = logger;
    }

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        var stopwatch = Stopwatch.StartNew();
        var actionName = context.ActionDescriptor.DisplayName ?? "Unknown MVC action";

        try
        {
            await next();
        }
        finally
        {
            stopwatch.Stop();
            _logger.LogInformation(
                "MVC action {ActionName} took {ElapsedMilliseconds} ms",
                actionName,
                stopwatch.ElapsedMilliseconds);
        }
    }
}
~~~

Register the filter as a scoped service and add it to MVC options with `options.Filters.AddService<ActionDurationLogFilter>()`. Structured logging records fields separately so they can be searched. The filter logs duration even when action execution throws, and it does not change the response body.

**Why this is a solution:** the filter wraps action execution, uses `finally` to record duration in both success and failure paths, and writes a structured log event through the injected logger.

## Chapter recap

- MVC filters run around controller action processing and result execution.
- Middleware covers broader request pipeline behavior.
- Use authorization services for access checks and exception middleware for application-wide failures.
- Register dependency-using filters through dependency injection.
- Keep filters and conventions narrow, explicit, and testable.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
