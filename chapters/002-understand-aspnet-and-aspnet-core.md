# Chapter 002 - Understand ASP.NET and ASP.NET Core

## The names can be confusing

ASP.NET is the family name for Microsoft's web development technologies built with .NET. ASP.NET Core is the modern web framework used throughout these notes. It runs on current .NET and supports web pages, APIs, real-time features, and interactive applications.

Older applications may use ASP.NET on the .NET Framework. These applications often depend on Windows-specific hosting and older APIs such as `System.Web`. ASP.NET Core uses a different host and request pipeline. The two share ideas such as C#, HTTP, routes, and controllers, but their project files and APIs are not identical.

A useful distinction is:

- **ASP.NET Framework:** The older web stack built on .NET Framework. Existing applications can still need maintenance, but its APIs do not automatically work in ASP.NET Core.
- **ASP.NET Core:** The modern web framework used in this course. It is designed for current .NET, supports multiple operating systems, and uses a configurable middleware pipeline.
- **.NET:** The runtime and developer platform used to build modern applications. The SDK creates and builds projects; the runtime executes them.

## Same problem, different application model

An older ASP.NET application may rely on a large framework-managed application lifecycle and `System.Web` types. A new ASP.NET Core application commonly configures a host, services, and a request pipeline in `Program.cs`.

~~~csharp
var builder = WebApplication.CreateBuilder(args);

// Register app services before building the host.
var app = builder.Build();

// Map request handlers after building the host.
app.MapGet("/", () => "Welcome");

app.Run();
~~~

The order is meaningful. `builder.Services` is where many framework and application services are registered. `builder.Build()` creates the app. The `app` object then configures request handling and starts the server with `Run()`.

## What you can build with ASP.NET Core

The framework supports several ways to create a user experience or service:

- **Minimal APIs:** Direct route handlers with small amounts of setup, useful for focused HTTP APIs and small services.
- **Controller-based APIs:** Classes group related HTTP actions and support attribute-based routing and filters.
- **MVC:** Controllers select views to create server-rendered HTML pages.
- **Razor Pages:** Page-oriented server-rendered apps where a page and its handlers are organized together.
- **Blazor:** Interactive user interfaces built from reusable Razor components and C#.
- **SignalR:** Real-time communication for features such as live status updates and chat.
- **gRPC:** A structured remote procedure call approach, often used between services.

These are different tools within the same web framework. A small web application does not need to use all of them.

## Example: choosing a starting point

Imagine three projects:

1. A small JSON service that exposes `/api/weather`. A Minimal API may be a clear starting point.
2. A server-rendered catalog where users browse products and submit forms. MVC or Razor Pages may fit better.
3. A dashboard that updates live when a job finishes. A server-rendered or Blazor UI can be combined with SignalR for real-time updates.

Pick an approach based on the application and team's needs. A framework name alone does not make one architecture correct for every project.

## Compatibility is not automatic

Code written for ASP.NET Framework might include types such as `HttpContext.Current`, `Global.asax`, or `System.Web.Mvc`. ASP.NET Core uses different types and startup configuration. A file may compile in one project and fail in another because the referenced framework is different.

When you inspect a project, check:

- Its target framework in the project file.
- Which SDK and runtime are installed.
- Its package references.
- Whether it uses `System.Web` or ASP.NET Core namespaces.
- How the app starts and which server or hosting environment it expects.

Do not attempt a large migration by renaming the project or changing one target framework value. First inventory dependencies, choose a migration strategy, and test behavior in small steps.

## A tiny comparison of route styles

A Minimal API route can be written directly in `Program.cs`:

~~~csharp
var app = WebApplication.Create();

app.MapGet("/api/greeting", () => new { Message = "Hello" });

app.Run();
~~~

A controller-based API groups route handling in a class:

~~~csharp
[ApiController]
[Route("api/greeting")]
public class GreetingController : ControllerBase
{
    [HttpGet]
    public object Get()
    {
        return new { Message = "Hello" };
    }
}
~~~

A controller project also needs to register and map controllers:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
~~~

The two styles can serve a similar request. Later chapters explore their structure and tradeoffs. The controller example assumes the usual ASP.NET Core MVC namespace imports and a project configured for controllers.

## Common beginner mistakes

- Treating every old ASP.NET tutorial as if it applies to ASP.NET Core.
- Confusing the .NET Framework with current .NET.
- Mixing examples from different target framework versions without checking APIs.
- Adding both MVC and Razor Pages to a project without understanding which pages use which route model.
- Thinking that ASP.NET Core is only for APIs. It can also generate complete HTML applications.
- Thinking that a server-rendered site and an API are the same response. They can share services and data but usually have different response contracts.

## Exercises with answers

### 1. Which framework does this course focus on?

**Answer:** ASP.NET Core, the modern web framework for current .NET.

### 2. Does ASP.NET Core automatically support every `System.Web` API?

**Answer:** No. ASP.NET Core has a different host and request pipeline. Older APIs may require replacement or a migration strategy.

### 3. Which approach could be a simple starting point for a small JSON endpoint?

**Answer:** A Minimal API is often a straightforward starting point. Controller-based APIs are also available when their organization or features fit the project.

### 4. What is the difference between an SDK and a runtime?

**Answer:** The SDK provides tools to create, build, test, and publish applications. The runtime executes an application.

### 5. Can an ASP.NET Core app return HTML?

**Answer:** Yes. MVC, Razor Pages, and Blazor are among the approaches for creating browser-facing applications.

### 6. What should you check before trying to build an existing web project?

**Answer:** Check its target framework, installed SDK/runtime, dependencies, namespaces, and expected hosting model.

### 7. Why is changing only a project target framework not a complete migration plan?

**Answer:** The application may use APIs and packages that do not exist or behave differently in the target framework. Its startup, hosting, and request pipeline may also need changes.

## Coding challenge: Add two greetings with different styles

Build a Minimal API route `/api/hello/{name}` that returns a JSON object with the greeting, and a page route `/hello/{name}` that returns plain text. Handle an empty or whitespace name with a friendly fallback.

### Solution

~~~csharp
var app = WebApplication.Create();

static string SafeName(string? name)
{
    return string.IsNullOrWhiteSpace(name) ? "friend" : name.Trim();
}

app.MapGet("/api/hello/{name?}", (string? name) =>
    new { Message = $"Hello, {SafeName(name)}!" });

app.MapGet("/hello/{name?}", (string? name) =>
    Results.Text($"Hello, {SafeName(name)}!"));

app.Run();
~~~

Example behavior:

- `GET /api/hello/Asha` returns JSON containing `Hello, Asha!`.
- `GET /api/hello` returns JSON containing `Hello, friend!`.
- `GET /hello/Dev` returns a plain-text greeting.

The optional route parameter allows the fallback to run when no name is present. A production app might also constrain maximum name length or encode user input in HTML. This plain-text example does not render user input as HTML.

## Chapter recap

- ASP.NET Core is the framework used in this course; older ASP.NET Framework applications have a different model.
- Current .NET, its SDK, and runtime are related but distinct parts of the platform.
- ASP.NET Core supports APIs, server-rendered pages, interactive components, and real-time features.
- Choose a project style for the use case and verify project compatibility before adapting code.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
