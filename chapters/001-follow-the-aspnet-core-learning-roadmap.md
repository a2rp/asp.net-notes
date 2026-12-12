# Chapter 001 - Follow the ASP.NET Core Learning Roadmap

## What you will learn

ASP.NET Core is a framework for building websites and HTTP services with .NET and C#. A website can return HTML for a person using a browser. An API can return data, often JSON, for a mobile app, another server, or browser code.

A beginner does not need to learn every feature at once. This course starts with how a web request reaches an app, then builds up the pieces used to answer it. You will practice pages, APIs, data access, security, tests, and deployment in small steps.

## A simple picture of a web request

Imagine that a learner opens a task list in a browser:

1. The browser sends an HTTP request for a URL such as `/tasks`.
2. The ASP.NET Core server receives the request.
3. Middleware performs shared work such as error handling and logging.
4. Routing chooses the endpoint that matches the URL and HTTP method.
5. Your endpoint or page handler runs application code.
6. The app sends a response, such as an HTML page, JSON data, or an error status.

The browser does not directly call a C# method. It sends a network request, and the app decides how to handle it.

## ASP.NET and ASP.NET Core

ASP.NET is the broader name for Microsoft's web development platform. ASP.NET Core is the modern, cross-platform framework used in this course. Older ASP.NET technologies, such as Web Forms and the original ASP.NET MVC, use a different application model. Do not assume that old project instructions or APIs work in ASP.NET Core.

For example, an ASP.NET Core application commonly has a `Program.cs` file that configures services and the request pipeline:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello from ASP.NET Core");

app.Run();
~~~

The route `/` is the root path. When a request matches it, the endpoint returns the text response.

## The learning sequence

The 79 chapters are arranged in these stages:

1. **Foundations and setup:** Learn web basics, install tools, create and run an app, and understand its startup files.
2. **ASP.NET Core fundamentals:** Study middleware, configuration, dependency injection, logging, routing, and static files.
3. **Server-rendered pages:** Learn request data, forms, Razor syntax, Razor Pages, MVC, views, and validation.
4. **HTTP APIs:** Build endpoints, accept and validate JSON, document APIs, paginate results, and call other services.
5. **Data:** Connect an app to a database, model records, query with LINQ, and handle transactions.
6. **Security:** Add users and permissions, protect forms and APIs, handle secrets, and configure HTTPS and CORS.
7. **Interactive features:** Explore caching, real-time communication, Blazor, accessibility, and localization.
8. **Quality and operations:** Test, observe, troubleshoot, improve, publish, and deploy an app.
9. **Projects and review:** Build complete examples, solve review tasks, and use the glossary and study plan.

You can preview a topic before studying it deeply, but complete the early setup and HTTP chapters before relying on framework features.

## Prepare a safe practice workspace

Use a separate folder for course experiments. Keep a backup of anything important. Database and deployment exercises can change or remove data, so they should use disposable test data.

Before you begin, check that the .NET SDK is available:

~~~text
dotnet --info
~~~

This command prints installed SDK and runtime details. If the command is not found, the command-line tools are not available in the current terminal or are not installed.

Create and run a small empty web app:

~~~text
dotnet new web -o FirstAspNetApp
cd FirstAspNetApp
dotnet run
~~~

The `web` template creates a minimal ASP.NET Core application. The terminal prints the local addresses where the running development server listens. Open the address shown by your own terminal. Do not assume a particular port, because it can vary between runs and configurations.

Stop the server with `Ctrl+C` in the terminal. The server is a running process, so stopping it ends the local app.

## Terms to recognize

- **.NET SDK:** Tools used to create, build, test, and publish .NET applications.
- **C#:** The programming language used in the examples in this course.
- **HTTP:** The request and response protocol used by browsers and web services.
- **Endpoint:** A piece of application code selected for a matching request.
- **Middleware:** A component that can inspect or change a request or response and pass control along the pipeline.
- **HTML:** Markup used to describe the structure of a web page.
- **JSON:** A text format commonly used to exchange structured data through APIs.
- **Dependency injection:** A way for an app to provide a class with the services it needs.

## Worked example: choose a response type

Suppose a task app has two users:

- A person opens `/tasks` in a browser and expects a page with headings and buttons. A server-rendered page can return HTML.
- A mobile app asks for the task list and expects structured records. An API can return JSON, for example `[{"id":1,"title":"Read chapter"}]`.

Both are HTTP responses. The response format depends on the endpoint's purpose and its client.

A minimal endpoint that returns a JSON-shaped object can look like this:

~~~csharp
var app = WebApplication.Create();

app.MapGet("/api/tasks", () => new[]
{
    new { Id = 1, Title = "Read chapter", IsDone = false },
    new { Id = 2, Title = "Try the example", IsDone = true }
});

app.Run();
~~~

ASP.NET Core serializes the returned objects into JSON for the HTTP response. Later chapters explain response codes, serialization, validation, and API design in more detail.

## Exercises with answers

### 1. What is the difference between a website page and an API response?

**Answer:** A page commonly returns HTML for a browser to display. An API commonly returns structured data such as JSON for another program to use. Both travel in HTTP responses.

### 2. What does routing decide?

**Answer:** Routing matches request details such as the URL path and HTTP method to an endpoint in the application.

### 3. Why should you use a disposable database for practice?

**Answer:** Some exercises insert, update, or delete records. A disposable database lets you learn and recover from mistakes without risking important data.

### 4. What is the purpose of `dotnet --info`?

**Answer:** It reports installed .NET SDK and runtime information so you can check which tools are available in the current environment.

### 5. Does `/api/tasks` always mean the response must be JSON?

**Answer:** The path name alone does not force a response format. The endpoint implementation and HTTP content negotiation determine what the app returns. API routes are commonly designed to return JSON.

### 6. Why do the examples use ASP.NET Core rather than older ASP.NET project instructions?

**Answer:** ASP.NET Core has a different application model from older ASP.NET technologies. Their project templates, startup patterns, and APIs are not interchangeable.

## Coding challenge: Add a greeting endpoint

Create a minimal ASP.NET Core route at `/hello/{name}`. It should return a greeting using the name from the URL. Add another route `/square/{number:int}` that returns the square of an integer.

### Solution

~~~csharp
var app = WebApplication.Create();

app.MapGet("/hello/{name}", (string name) => $"Hello, {name}!");

app.MapGet("/square/{number:int}", (int number) => number * number);

app.Run();
~~~

Example requests and results:

- `GET /hello/Asha` returns `Hello, Asha!`.
- `GET /square/7` returns the number `49`.
- `GET /square/hello` does not match the integer route constraint.

This small challenge uses route parameters and an integer constraint. It does not yet validate a person's name or handle overflow for very large integers. Those are useful follow-up concerns as you learn input validation and error handling.

## Chapter recap

- ASP.NET Core handles HTTP requests and creates HTTP responses.
- Pages commonly return HTML, while APIs commonly return JSON.
- Middleware, routing, and endpoints each have a role in processing a request.
- Use a compatible .NET SDK and practice with disposable data.
- Learn one layer at a time, then combine the layers in projects.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
