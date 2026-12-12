# Chapter 011 - Build the Request Pipeline with Middleware

## What is middleware?

Middleware is a component in the request pipeline. It can inspect or change the request, call the next component, inspect or change the response, or stop processing and return a response immediately.

Picture a request moving through a line of components:

~~~text
Request -> error handling -> logging -> routing -> endpoint
Response <- error handling <- logging <- routing <- endpoint
~~~

When middleware calls the next component, control moves forward. When that component finishes, control returns to the earlier middleware. This makes it possible to run work both before and after an endpoint.

## Add middleware with Use

A simple request logger can inspect the method and path before passing control onward:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine($"Starting {context.Request.Method} {context.Request.Path}");
    await next(context);
    Console.WriteLine($"Finished with {context.Response.StatusCode}");
});

app.MapGet("/", () => "Hello");
app.Run();
~~~

The first log happens before the endpoint. The second happens after the endpoint has produced its response status. Avoid logging secrets, authorization headers, or complete request bodies by default.

## Middleware can stop the pipeline

A middleware component can decide not to call `next`. For example, this temporary maintenance path returns a status without reaching later endpoints:

~~~csharp
app.Use(async (context, next) =>
{
    if (context.Request.Path == "/maintenance")
    {
        context.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        await context.Response.WriteAsync("Service temporarily unavailable.");
        return;
    }

    await next(context);
});
~~~

This is called short-circuiting. It should be deliberate. If middleware forgets to call `next` for an ordinary request, the endpoint later in the pipeline will not run.

## Ordering changes behavior

Middleware is usually executed in the order it is registered. Response work often runs in reverse order because the earlier middleware resumes after `next` completes.

Consider a simplified pipeline:

~~~csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("A before");
    await next(context);
    Console.WriteLine("A after");
});

app.Use(async (context, next) =>
{
    Console.WriteLine("B before");
    await next(context);
    Console.WriteLine("B after");
});

app.MapGet("/", () => "Endpoint");
~~~

For a matching request, the log order is:

~~~text
A before
B before
B after
A after
~~~

The first middleware wraps the rest of the pipeline.

## Common middleware responsibilities

ASP.NET Core includes middleware for tasks such as:

- Handling exceptions and creating error responses.
- Redirecting requests to HTTPS.
- Serving static files.
- Applying routing and endpoint selection.
- Authenticating a user and enforcing authorization.
- Compressing responses or applying caching behavior.

A typical production pipeline needs these concerns configured in a deliberate order. Authentication must establish who the user is before authorization checks what that user can do. Error handling should be early enough to observe exceptions from later middleware and endpoints.

A simplified order might look like this:

~~~csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler();
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/", () => "Home");
~~~

This excerpt shows ordering concepts, not a complete production configuration. Exception handling requires a configured error-handling strategy, and authentication requires a registered scheme. Public static files are commonly served without requiring a signed-in user. Keep private files outside the public static-file path and serve them through authorized handlers.

## Use, Map, and Run

- `Use` adds middleware that can call the next component.
- `Map` can branch the pipeline based on a path or condition. In Minimal APIs, `MapGet` and related methods map endpoints.
- `Run` can add terminal middleware that does not call a next component.

There is also a host-starting `app.Run()` method in the minimal hosting pattern. The word `Run` is used in both contexts, but the overloads have different purposes. Use the sample templates and check the method signature when the two meanings are confusing.

## Keep middleware focused

Custom middleware is useful for cross-cutting work that applies to many requests, such as request timing or a controlled header. A route-specific business rule usually belongs in the endpoint or an application service, not in global middleware.

A middleware class can be used when the logic needs dependencies or becomes too large for a lambda:

~~~csharp
public sealed class RequestLabelMiddleware
{
    private readonly RequestDelegate next;

    public RequestLabelMiddleware(RequestDelegate next)
    {
        this.next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        context.Response.Headers["X-App"] = "LearningApp";
        await next(context);
    }
}
~~~

Register the class with `app.UseMiddleware<RequestLabelMiddleware>()`. Keep the middleware class public and make sure its constructor and method signatures match the framework's expectations.

## Exercises with answers

### 1. What are the two main choices middleware has after inspecting a request?

**Answer:** It can call the next component and continue the pipeline, or it can stop and create a response itself.

### 2. In what order does request work enter middleware?

**Answer:** It enters in registration order. After the endpoint completes, response processing returns through the earlier middleware in reverse order.

### 3. Why should error handling middleware appear early?

**Answer:** It needs to wrap later middleware and endpoints so it can observe exceptions they throw and create an error response.

### 4. What does short-circuiting mean?

**Answer:** Middleware returns a response without calling the next component, so later middleware and endpoints do not run for that request.

### 5. Why should authentication run before authorization?

**Answer:** Authorization needs the authenticated identity and claims to decide whether the request is allowed.

### 6. Should custom middleware contain every endpoint's business logic?

**Answer:** No. Middleware should handle shared cross-cutting concerns. Route-specific application behavior belongs in endpoints or services.

### 7. Can a public static file become private just because the page that links to it requires login?

**Answer:** No. A user can request the file directly. Private files need protected storage and an authorized route that checks access.

## Coding challenge: Add a response timing header

Write middleware that measures how long later components take and adds an `X-Elapsed-Milliseconds` response header. Use `OnStarting` so the header is set before the response begins.

### Solution

~~~csharp
using System.Diagnostics;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    var timer = Stopwatch.StartNew();
    context.Response.OnStarting(() =>
    {
        timer.Stop();
        context.Response.Headers["X-Elapsed-Milliseconds"] =
            timer.ElapsedMilliseconds.ToString();
        return Task.CompletedTask;
    });

    await next(context);
});

app.MapGet("/", () => "Timed response");
app.Run();
~~~

The timer includes the downstream pipeline and endpoint work. The header is not a precise performance benchmark because it also includes scheduling and request-processing overhead. Do not expose detailed timing data publicly if it could reveal sensitive operational information.

## Chapter recap

- Middleware wraps request processing and can inspect both request and response.
- Registration order matters, and short-circuiting prevents later components from running.
- Authentication and authorization have different jobs and must be ordered correctly.
- Keep middleware focused on shared concerns and protect private files explicitly.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
