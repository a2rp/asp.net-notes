# Chapter 012 - Configure Environments and Application Settings

## Why configuration exists

Applications need values that can change without rewriting business logic. Examples include a display title, a feature switch, a database connection, and logging levels. ASP.NET Core combines values from configuration providers into one configuration view.

Common providers include JSON settings files, environment variables, command-line arguments, and user secrets for local development. Later providers can override earlier values with the same key. The exact defaults are established by the application builder, so a normal ASP.NET Core app already loads common sources.

## Use appsettings.json

An appsettings file uses JSON name and value pairs. For example:

~~~json
{
  "WelcomeMessage": "Hello from configuration",
  "Catalog": {
    "PageSize": 20
  }
}
~~~

Nested properties become keys with a colon separator:

- `WelcomeMessage`
- `Catalog:PageSize`

Read a simple value from the configuration object:

~~~csharp
var builder = WebApplication.CreateBuilder(args);

string title = builder.Configuration["WelcomeMessage"] ?? "Welcome";
int pageSize = builder.Configuration.GetValue<int>("Catalog:PageSize");

var app = builder.Build();
app.MapGet("/settings-preview", () => new { Title = title, PageSize = pageSize });
app.Run();
~~~

Configuration values are text underneath. Typed helpers such as `GetValue<int>` convert a value and report an error if it cannot be converted.

## Use environment-specific settings

An application commonly runs in Development, Staging, or Production. `appsettings.Development.json` can override values from `appsettings.json` during local development. For example:

~~~json
{
  "WelcomeMessage": "Hello from the development settings"
}
~~~

The environment name is available through the host environment object:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapGet("/dev-only", () => "This route is for local development.");
}

app.MapGet("/", () => "The app is running.");
app.Run();
~~~

Avoid enabling a detailed developer error page in a public production environment. Environment-specific code should be explicit and reviewed.

## Override a setting with an environment variable

Environment variables are useful for deployment because the host can provide values without changing the project files. Nested configuration keys use a double underscore in environment variable names.

For the key `Catalog:PageSize`, use an environment variable named:

~~~text
Catalog__PageSize
~~~

In PowerShell, a temporary variable for the current terminal can be set like this:

~~~powershell
$env:Catalog__PageSize = "50"
dotnet run
~~~

A new process launched from that terminal receives the value. Other shells and hosting platforms use their own environment variable configuration controls.

Do not put a secret in a command that will be saved in shell history or pasted into logs. Use an approved secret management process.

## Understand configuration precedence

If multiple providers supply the same key, the later provider generally wins. In the default web application setup, JSON settings can be overridden by environment variables and command-line arguments.

Example:

- `appsettings.json` sets `Catalog:PageSize` to 20.
- A development settings file sets it to 30.
- An environment variable sets it to 50.

The running application sees 50 when all of those providers are loaded in the expected order. This makes the same build usable in different environments with different settings.

When a value surprises you, check its key and every provider that may define it. Do not add a new provider before understanding the existing order.

## Bind related settings with the options pattern

Reading many individual strings can become hard to maintain. Bind a configuration section to a class:

~~~csharp
public sealed class CatalogOptions
{
    public int PageSize { get; set; } = 20;
    public string Currency { get; set; } = "USD";
}
~~~

Register it before building the app:

~~~csharp
builder.Services.Configure<CatalogOptions>(
    builder.Configuration.GetSection("Catalog"));
~~~

Inject `IOptions<CatalogOptions>` into a service or endpoint:

~~~csharp
app.MapGet("/catalog-settings", (IOptions<CatalogOptions> options) =>
{
    var catalog = options.Value;
    return Results.Ok(new
    {
        catalog.PageSize,
        catalog.Currency
    });
});
~~~

A complete Program.cs can be:

~~~csharp
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<CatalogOptions>(
    builder.Configuration.GetSection("Catalog"));

var app = builder.Build();

app.MapGet("/catalog-settings", (IOptions<CatalogOptions> options) =>
    Results.Ok(new
    {
        options.Value.PageSize,
        options.Value.Currency
    }));

app.Run();

public sealed class CatalogOptions
{
    public int PageSize { get; set; } = 20;
    public string Currency { get; set; } = "USD";
}
~~~

The endpoint example is for learning configuration binding. In a real app, configuration is usually consumed inside a service rather than exposed directly to every client.

## Settings are not all secrets

A setting such as a page size or a public display title is ordinary configuration. Passwords, private keys, and access tokens are secrets. Do not commit production secrets into appsettings files or source control.

For local development, use the development secret mechanism supported by the .NET tooling. For deployment, use a protected secret store or environment configuration managed by the hosting platform. Restrict who can read secrets and rotate them if they are exposed.

## Validate configuration early

Missing or malformed configuration can cause confusing errors later. Validate required values during startup when possible.

~~~csharp
string? connectionName = builder.Configuration["ConnectionName"];
if (string.IsNullOrWhiteSpace(connectionName))
{
    throw new InvalidOperationException(
        "The ConnectionName setting is required.");
}
~~~

This check fails early with a clear message. Avoid including the secret value itself in an exception or log.

## Exercises with answers

### 1. What does configuration precedence mean?

**Answer:** When several providers define the same key, the provider with higher precedence supplies the value the app reads.

### 2. What environment variable name represents `Catalog:PageSize`?

**Answer:** `Catalog__PageSize`, using two underscores for the nested separator.

### 3. Should a production database password be stored in a committed JSON file?

**Answer:** No. Store it through a protected secret-management process and limit access to it.

### 4. What is an environment-specific settings file useful for?

**Answer:** It can provide non-secret configuration overrides for a particular environment, such as local development.

### 5. Why use an options class for a group of related settings?

**Answer:** It gives the configuration section a typed, discoverable shape and makes it easier to inject and validate as a unit.

### 6. What should happen when a required setting is missing?

**Answer:** The app should fail early with a clear diagnostic that identifies the missing key without revealing secret values.

### 7. Is a developer exception page appropriate for a public production environment?

**Answer:** No. It can expose implementation details. Use a controlled production error response instead.

## Coding challenge: Add a configurable welcome banner

Create a `Banner` configuration section with a `Title` value. Bind it to a class and add a GET route `/banner` that returns the title. Use a default value if the setting is missing.

### Solution

In `appsettings.json`:

~~~json
{
  "Banner": {
    "Title": "Welcome to the learning app"
  }
}
~~~

In `Program.cs`:

~~~csharp
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);
builder.Services.Configure<BannerOptions>(
    builder.Configuration.GetSection("Banner"));

var app = builder.Build();

app.MapGet("/banner", (IOptions<BannerOptions> options) =>
    new { Title = options.Value.Title });

app.Run();

public sealed class BannerOptions
{
    public string Title { get; set; } = "Welcome";
}
~~~

If the section is not present, the class property keeps its default. If it is present, the configuration binder fills the property. For a production app, add validation for required settings and avoid exposing sensitive configuration through a route.

## Chapter recap

- Configuration separates changeable settings from application code.
- JSON files, environment variables, and command-line arguments can provide values.
- Later providers can override earlier values for the same key.
- Use environment-specific settings for environment differences and secret stores for secrets.
- Bind related settings to options classes and validate required values early.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
