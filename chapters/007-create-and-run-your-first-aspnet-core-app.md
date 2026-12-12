# Chapter 007 - Create and Run Your First ASP.NET Core App

## Create a project from a template

A project template creates a starting set of files so you can focus on learning instead of hand-writing build configuration.

Open a terminal in the folder where you keep practice projects and run:

~~~text
dotnet new web -o FirstWebApp
cd FirstWebApp
dotnet run
~~~

The `web` template creates a small ASP.NET Core application. The first command creates a folder called `FirstWebApp`. The second command changes the terminal's current folder. The third builds and starts the app.

Wait for the terminal to print that the app is listening. Keep that terminal open while testing. Copy the local address printed by the app into a browser. Stop the process with `Ctrl+C` when finished.

## Read the first Program.cs

A basic minimal application can look like this:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello, ASP.NET Core!");

app.Run();
~~~

Line by line:

1. `WebApplication.CreateBuilder(args)` prepares the application builder and reads command-line arguments and standard configuration.
2. `builder.Build()` creates the web application.
3. `MapGet` registers a handler for GET requests to the root path.
4. The lambda returns a string response.
5. `Run()` starts the application and waits for requests.

The `args` variable is available because top-level C# programs provide command-line arguments without requiring you to write a `Main` method.

## Add another route

Add a route for a simple status response:

~~~csharp
app.MapGet("/status", () => new
{
    State = "Ready",
    Version = 1
});
~~~

ASP.NET Core converts the returned object into JSON. Visit the path `/status` on the local address printed by the app. The response contains a state and version value.

A path begins with `/`. Route paths are relative to the host address. For example, `/status` and `/products` are separate route paths.

## Test from a terminal

Use the local address displayed in the terminal. A command-line HTTP client can make a request:

~~~text
curl.exe "<paste the local address printed by the app, followed by /status>"
~~~

In PowerShell, `Invoke-RestMethod` can also call the printed local address. Because the address and port are selected by the app's launch configuration, use the actual one printed in your terminal instead of copying a guessed port.

If you see the expected JSON, the process is running, the request reached the app, the route matched, and the handler returned a response.

## Run with automatic restart

For supported SDK templates, `dotnet watch run` watches source files and restarts or refreshes the app as you edit:

~~~text
dotnet watch run
~~~

Keep this command in a separate terminal if you need another shell for Git or other commands. If a file change causes a compilation error, the app cannot reload that change successfully. Read the error, fix the source, and let the watcher try again.

## Understand the three common outcomes

- The terminal shows a **build error**: the source or project did not compile.
- The app starts, but the request returns **404**: no route matched that path and method.
- The request returns **500**: a server-side operation failed while handling it.

These cases have different causes. A 404 is not proof that the server is stopped. A 500 is not fixed by changing the route path unless the route itself caused the failure.

## Exercises with answers

### 1. What does `dotnet new web -o FirstWebApp` do?

**Answer:** It creates a new ASP.NET Core web project in a folder named `FirstWebApp`.

### 2. What does `app.MapGet("/", ...)` register?

**Answer:** A handler for HTTP GET requests whose path matches the root path `/`.

### 3. Why should the terminal remain open after `dotnet run`?

**Answer:** The terminal is running the server process. Closing or stopping it stops the local app.

### 4. What is a common reason for a 404 on `/status`?

**Answer:** The route may not have been added, the app may not have rebuilt, or the request may have used a different path or HTTP method.

### 5. Why should you use the actual local address printed by the app?

**Answer:** The port and address can be determined by launch configuration and may differ from another person's output.

### 6. Does a successful startup prove every endpoint works?

**Answer:** No. Startup proves the host began running. Send requests to the endpoints and check their responses.

## Coding challenge: Build a tiny welcome service

Add three GET routes:

- `/` returns a plain welcome message.
- `/status` returns JSON with a `Ready` state.
- `/greet/{name}` returns a personalized greeting, using `friend` if the name is blank.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Welcome to the practice app.");

app.MapGet("/status", () => new { State = "Ready" });

app.MapGet("/greet/{name?}", (string? name) =>
{
    string safeName = string.IsNullOrWhiteSpace(name)
        ? "friend"
        : name.Trim();

    return $"Hello, {safeName}!";
});

app.Run();
~~~

Try `/`, `/status`, `/greet/Asha`, and `/greet`. The last route uses the optional parameter and displays the fallback. A production app that places user-controlled values into HTML should use an HTML-encoding mechanism. This example returns a plain text response.

## Chapter recap

- Templates create the project structure and build configuration.
- `Program.cs` configures and starts the minimal web app.
- Endpoints are matched by HTTP method and path.
- Test the actual local address and check status codes and response bodies.
- Build, routing, and server errors are different problems with different clues.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
