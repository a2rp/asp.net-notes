# Chapter 010 - Understand Program.cs and the Application Host

## What does Program.cs do?

In a modern ASP.NET Core project, `Program.cs` is the main place where the application is assembled. It usually configures services, builds the host, defines request handling, and starts the app.

~~~csharp
var builder = WebApplication.CreateBuilder(args);

// Register services before building the application.

var app = builder.Build();

// Add middleware and endpoints after building the application.

app.Run();
~~~

The comments show two common phases. The builder phase configures the application. The built app phase configures how requests are processed and starts the host.

## The builder phase

`WebApplication.CreateBuilder(args)` prepares configuration, logging, dependency injection, and web hosting defaults. The `args` array contains command-line arguments passed to the app.

~~~csharp
var builder = WebApplication.CreateBuilder(args);

builder.Configuration.AddEnvironmentVariables();

var app = builder.Build();
~~~

Web projects already load common configuration sources by default. You do not need to add providers manually unless the application has a specific reason. The purpose of the example is to show that configuration belongs to the builder phase.

Register framework features and your own services before calling `Build`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorPages();

var app = builder.Build();
~~~

Later chapters explain what `AddRazorPages` registers and how to inject services.

## The application phase

After `Build`, use the `app` object to define middleware and endpoints:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Home");
app.MapGet("/about", () => new
{
    Name = "LearningApp",
    Purpose = "Practice ASP.NET Core"
});

app.Run();
~~~

`MapGet` adds an endpoint. `Run` starts the host and keeps the process available to handle requests. While it is running, closing the terminal or pressing `Ctrl+C` requests shutdown.

## What the host manages

The host coordinates the lifetime and shared services of the application. It brings together items such as:

- The web server that accepts connections.
- The dependency injection container.
- Configuration providers.
- Logging providers.
- The middleware pipeline and endpoints.
- Startup and graceful shutdown behavior.

This coordination means that your endpoint code usually does not manually create a network listener or keep a custom while-loop running.

## Top-level statements

Modern C# templates use top-level statements, so a small app does not need an explicit `Program` class and `Main` method. The code in `Program.cs` still compiles into an entry point.

An older style might look like this:

~~~csharp
public static class Program
{
    public static void Main(string[] args)
    {
        // Application startup would be configured here.
    }
}
~~~

Do not mix a second explicit entry point into a top-level program without a specific reason. For beginner projects, follow the template style already generated.

## Run and run asynchronously

A small course app can start with:

~~~csharp
app.Run();
~~~

An asynchronous entry point can use:

~~~csharp
await app.RunAsync();
~~~

`RunAsync` returns a task that completes when the host shuts down. Top-level statements support `await`. Choose one form and keep the app's lifetime handling clear. You usually do not need to call `RunAsync` manually just to await every route operation.

## Configure listening addresses carefully

The host and launch profile can influence which local address and port the app uses. Prefer the address printed by the running app during development. Avoid hard-coding a port in several locations when a launch profile or environment configuration already controls it.

Do not expose development diagnostic details through public endpoints. Startup configuration can read machine and environment information, but only return information an intended client should see.

## Read a Program.cs from top to bottom

When opening a new project, identify:

1. Where the builder is created.
2. Which services are registered.
3. Where the app is built.
4. Which middleware is added and in what order.
5. Which endpoints are mapped.
6. How the host is started.

This sequence gives you a map before you begin changing code.

## Exercises with answers

### 1. What does `WebApplication.CreateBuilder(args)` prepare?

**Answer:** It prepares the app builder with common configuration, logging, dependency injection, and web hosting defaults.

### 2. When should services be registered?

**Answer:** Register them through `builder.Services` before `builder.Build()`.

### 3. When should endpoints and middleware be configured?

**Answer:** They are usually configured on the built `app` after `builder.Build()`.

### 4. What does `app.Run()` do in the minimal hosting pattern?

**Answer:** It starts the host and waits for the app to shut down.

### 5. Does a top-level Program.cs mean the app has no entry point?

**Answer:** No. The compiler generates the entry point. Top-level statements simply let the source omit the explicit `Main` method boilerplate.

### 6. Why should middleware order be reviewed from top to bottom?

**Answer:** Middleware can inspect a request, pass it to the next component, or end processing. Its order can change the behavior of the request pipeline.

### 7. Should an app return full environment paths to every caller?

**Answer:** No. Such details can reveal internal deployment information. Return only information the client needs and is authorized to see.

## Coding challenge: Add an application information route

Create an app with a root message and a `/about` JSON route. The route should include a fixed application name and the current environment name. Do not expose configuration secrets.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "The application host is running.");

app.MapGet("/about", (IWebHostEnvironment environment) =>
    Results.Ok(new
    {
        Application = "LearningApp",
        Environment = environment.EnvironmentName
    }));

app.Run();
~~~

The environment is supplied by the host through dependency injection. The response contains only a name and environment label. In a production application, review whether even that information should be public.

## Chapter recap

- Program.cs assembles the web host and app.
- Register services before building; configure request handling after building.
- The host manages shared services, the server, and app lifetime.
- Top-level statements are a concise way to write the program entry point.
- Keep startup order understandable and avoid disclosing internal settings.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
