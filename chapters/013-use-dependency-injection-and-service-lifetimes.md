# Chapter 013 - Use Dependency Injection and Service Lifetimes

## What is dependency injection?

A class often needs help from another class. For example, an endpoint may need a service that calculates a greeting, reads data, or checks permissions. Dependency injection means that the application provides those dependencies instead of making each class construct its own hidden dependencies.

Without dependency injection, a class might create its helper directly:

~~~csharp
var service = new GreetingService();
~~~

This ties the caller to one concrete implementation. With dependency injection, the caller depends on an interface and the host supplies an implementation.

## Define a service contract

An interface describes what a service can do:

~~~csharp
public interface IGreetingService
{
    string CreateGreeting(string? name);
}
~~~

A class implements that contract:

~~~csharp
public sealed class GreetingService : IGreetingService
{
    public string CreateGreeting(string? name)
    {
        if (string.IsNullOrWhiteSpace(name))
        {
            name = "friend";
        }

        return $"Hello, {name.Trim()}!";
    }
}
~~~

The interface does not say how a greeting is built. A different implementation could read a template, use a language choice, or be a fake for a test.

## Register and inject a service

Register a mapping before building the app:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IGreetingService, GreetingService>();

var app = builder.Build();

app.MapGet("/greet/{name?}",
    (string? name, IGreetingService greetings) =>
        greetings.CreateGreeting(name ?? "friend"));

app.Run();
~~~

ASP.NET Core creates the requested service and passes it to the endpoint. In Minimal APIs, registered services can be injected as handler parameters. In controller and Razor projects, constructors commonly receive dependencies.

## Constructor injection

A regular application service can receive its dependency in its constructor:

~~~csharp
public interface IClock
{
    DateTimeOffset UtcNow { get; }
}

public sealed class SystemClock : IClock
{
    public DateTimeOffset UtcNow => DateTimeOffset.UtcNow;
}

public sealed class ReportService
{
    private readonly IClock clock;

    public ReportService(IClock clock)
    {
        this.clock = clock;
    }

    public string CreateLabel()
    {
        return $"Generated at {clock.UtcNow:O}";
    }
}
~~~

Register the services:

~~~csharp
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddScoped<ReportService>();
~~~

When the container creates `ReportService`, it finds the `IClock` registration and supplies a `SystemClock` instance.

## Understand service lifetimes

ASP.NET Core's built-in container offers three common lifetimes:

### Transient

A new service instance is created each time it is requested from the container.

~~~csharp
builder.Services.AddTransient<IFormatter, TextFormatter>();
~~~

Use transient for small, stateless services that do not need to share per-request state.

### Scoped

A service is created once per dependency injection scope. In a normal web request, scoped services are shared within that request and disposed at its end.

~~~csharp
builder.Services.AddScoped<IOrderService, OrderService>();
~~~

Scoped is commonly used for request-level work and database contexts. Do not keep a scoped service in a singleton.

### Singleton

A single instance is created for the application's service container lifetime and reused. Singletons may be called by many requests at the same time.

~~~csharp
builder.Services.AddSingleton<IClock, SystemClock>();
~~~

A singleton should be thread-safe and should not capture request-specific data or a scoped dependency.

## Compare the lifetimes

| Lifetime | New instance | Common example | Caution |
| --- | --- | --- | --- |
| Transient | Each resolution | Stateless formatter | Many objects may be created |
| Scoped | Once per scope, usually per request | Request service or database context | Do not inject directly into a singleton |
| Singleton | Once per container | Immutable configuration helper | Must be safe for concurrent use |

Choose a lifetime based on the service's state and dependencies, not just speed. A wrong lifetime can cause shared mutable state, data leakage between requests, or disposed-object failures.

## Avoid the service locator pattern

A service locator asks the container for arbitrary dependencies from inside application logic:

~~~csharp
var service = app.Services.GetRequiredService<IGreetingService>();
~~~

This hides what a class needs. Prefer constructor or handler-parameter injection so dependencies are visible in the class signature.

## Test with a replacement implementation

Because a caller uses an interface, a test can provide a controlled implementation:

~~~csharp
public sealed class FixedGreetingService : IGreetingService
{
    public string CreateGreeting(string? name) => "Test greeting";
}
~~~

Tests can register the fake instead of the production service. This makes it possible to test routing and response behavior without depending on a real external service.

## Exercises with answers

### 1. What does dependency injection provide?

**Answer:** It provides a class with the services it needs, making dependencies explicit and easier to replace or test.

### 2. Which lifetime is commonly used for a request-level service?

**Answer:** Scoped, because one instance is shared within a request scope and disposed when that scope ends.

### 3. Which lifetime is safe for a stateless, thread-safe clock helper?

**Answer:** Singleton can be appropriate if it has no request-specific state and is safe for concurrent calls. Transient could also work, but would create more instances.

### 4. Why should a singleton not directly capture a scoped service?

**Answer:** The singleton can outlive the scoped service and may retain a dependency beyond its intended scope. This can cause invalid lifetimes or incorrect shared request state.

### 5. What is constructor injection?

**Answer:** Dependencies are passed into a class through its constructor and stored for use by that class.

### 6. Why is an interface useful in a test?

**Answer:** A test can supply a fake implementation with predictable behavior without changing the production caller.

### 7. What is a common problem with a singleton that stores the current user's name in a field?

**Answer:** Multiple requests can share the same singleton, so one user's data could leak into another request or be overwritten by concurrent work.

## Coding challenge: Inject a greeting service

Create an interface and a service that formats a greeting. Register it as scoped and add `/greet/{name}`. If the name is missing or blank, use `friend`.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IGreetingService, GreetingService>();

var app = builder.Build();

app.MapGet("/greet/{name?}",
    (string? name, IGreetingService greetings) =>
        greetings.CreateGreeting(name));

app.Run();

public interface IGreetingService
{
    string CreateGreeting(string? name);
}

public sealed class GreetingService : IGreetingService
{
    public string CreateGreeting(string? name)
    {
        string safeName = string.IsNullOrWhiteSpace(name)
            ? "friend"
            : name.Trim();

        return $"Hello, {safeName}!";
    }
}
~~~

The handler depends on the interface, not the concrete class. ASP.NET Core resolves the scoped service for each request. The service has no mutable fields, so its behavior does not store one request's name for another request.

## Chapter recap

- Dependency injection makes class requirements explicit and replaceable.
- Register services before building the host.
- Transient, scoped, and singleton lifetimes have different sharing rules.
- Keep singleton services thread-safe and free of scoped dependencies.
- Prefer constructor or endpoint-parameter injection over hidden service lookups.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
