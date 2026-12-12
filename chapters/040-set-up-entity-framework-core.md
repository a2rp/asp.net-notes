# Chapter 040 - Set Up Entity Framework Core

Entity Framework Core, often called EF Core, is an object-relational mapper for .NET. It lets C# code query and update relational database data through entity types, a database context, and LINQ. A database provider translates those operations for a specific database engine.

This chapter sets up a small ASP.NET Core app with SQLite because it is convenient for local learning. A production app may use another relational database and its matching provider. Keep EF Core runtime, provider, and tooling versions compatible with the target framework.

## Install the database provider

From the directory containing the web project, add the EF Core provider package for the database you chose:

~~~powershell
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
~~~

The provider package brings in EF Core components required to connect to SQLite. If your project targets a different database, use that database's EF Core provider rather than adding SQLite as well. Check that the provider supports the EF Core version used by the project.

Database migrations are managed with EF Core tools. Install or use the `dotnet-ef` tool version compatible with the runtime packages, then add the design-time package when required by the project. Tool installation is separate from provider installation.

After installing packages, restore and build:

~~~powershell
dotnet restore
dotnet build
~~~

A successful build confirms that package references and project target settings are consistent. It does not yet prove that the app can connect to a database.

## Add a connection string

Store a local SQLite connection string in development configuration:

~~~json
{
  "ConnectionStrings": {
    "School": "Data Source=school.db"
  }
}
~~~

`appsettings.Development.json` is appropriate for a local non-secret file path. Do not commit database passwords or production credentials. Use a secret manager or protected deployment configuration for sensitive values.

A relative SQLite path is resolved from the application's working directory. Make sure that location is writable and is the one you expect. For deployed apps, choose a durable storage path and backup strategy. An ephemeral container filesystem may disappear during replacement.

## Register the context

Create a context class and register it with the chosen provider:

~~~csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("School")
    ?? throw new InvalidOperationException("Connection string 'School' is missing.");

builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlite(connectionString));

builder.Services.AddScoped<ICourseCatalog, CourseCatalog>();

var app = builder.Build();
app.MapGet("/health", () => Results.Ok(new { status = "ok" }));
app.Run();
~~~

The registration makes `SchoolContext` available through dependency injection. `AddDbContext` registers the context with a scoped lifetime by default, which is appropriate for ordinary request-scoped work. Do not store a context in a singleton or use the same instance concurrently from multiple requests.

## Create the first context and entity

A `DbContext` represents a session with the database and exposes entity sets:

~~~csharp
using Microsoft.EntityFrameworkCore;

public sealed class SchoolContext(DbContextOptions<SchoolContext> options)
    : DbContext(options)
{
    public DbSet<Course> Courses => Set<Course>();
}

public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public int LessonCount { get; set; }
}
~~~

EF Core discovers entity types through `DbSet` properties and model configuration. `Id` is conventionally recognized as a primary key. More explicit mapping, constraints, and relationships are covered in later chapters.

## Query through the context

Inject the context into a service or handler and query asynchronously:

~~~csharp
public sealed class CourseCatalog(SchoolContext db)
{
    public async Task<IReadOnlyList<Course>> GetCoursesAsync(
        CancellationToken cancellationToken)
    {
        return await db.Courses
            .AsNoTracking()
            .OrderBy(course => course.Title)
            .ToListAsync(cancellationToken);
    }
}
~~~

`AsNoTracking` is useful for read-only queries because EF Core does not need to track changes to those entities. Use tracking when you intend to modify an entity and save it through the same context.

Avoid returning entity types directly from a public API. Map results to response DTOs so the API does not accidentally reveal internal fields or navigation properties.

## Create a database during local learning

For a quick disposable experiment, `EnsureCreated` can create a database directly from the current model:

~~~csharp
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<SchoolContext>();
    await db.Database.EnsureCreatedAsync();
}
~~~

This shortcut is for learning or throwaway databases. It does not create a migrations history and should not be used as a replacement for migrations in an evolving application. Once you begin using migrations, use them consistently to evolve the schema.

Do not run automatic schema changes blindly during every production app startup. Database deployment needs an intentional migration plan, backup strategy, and coordination with application releases.

## Understand the provider's job

An EF Core provider translates LINQ and model metadata into database-specific queries and commands. Providers differ in supported features and behavior. An operation that works with one provider may not translate the same way for another.

Use the same provider in integration tests when provider behavior matters. An in-memory test double can help unit-test application logic, but it does not verify SQL generation, foreign-key enforcement, or migrations.

## Troubleshoot setup problems

- **The provider method is missing:** confirm the provider package is installed and import `Microsoft.EntityFrameworkCore`.
- **The connection string is missing:** verify the configuration key and active environment.
- **The database file is not created:** check the working directory and filesystem permissions.
- **A version conflict appears:** align EF Core, provider, and tool versions.
- **Migrations command cannot find a project:** run it from the project directory or specify the project and startup project.
- **A query fails at runtime:** check whether the provider can translate the LINQ expression.

## Exercises with answers

1. **What is the purpose of an EF Core provider?**
   Answer: It translates EF Core operations and model metadata for a particular database engine.

2. **Which package is used by this chapter's SQLite sample?**
   Answer: `Microsoft.EntityFrameworkCore.Sqlite`.

3. **Where should database credentials for production be stored?**
   Answer: In protected deployment configuration or a secret manager, not in committed source files.

4. **What is the default lifetime of a context registered with `AddDbContext`?**
   Answer: Scoped.

5. **When is `AsNoTracking` useful?**
   Answer: For read-only queries where EF Core does not need to track changes.

6. **Is `EnsureCreated` the normal way to evolve a production database schema?**
   Answer: No. Use migrations for an evolving schema and deploy them through a deliberate process.

7. **Does an in-memory test prove that a database provider translates a query correctly?**
   Answer: No. Provider-specific behavior requires tests against that provider or an equivalent database setup.

## Solved coding challenge: configure a local course database

Register a SQLite context from configuration and add an endpoint that returns course summaries without tracking entity changes.

~~~csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("School")
    ?? throw new InvalidOperationException("Missing School connection string.");

builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlite(connectionString));

var app = builder.Build();
app.MapGet("/api/courses", async (SchoolContext db, CancellationToken cancellationToken) =>
{
    var courses = await db.Courses
        .AsNoTracking()
        .OrderBy(course => course.Title)
        .Select(course => new CourseSummary(course.Id, course.Title, course.LessonCount))
        .ToListAsync(cancellationToken);

    return Results.Ok(courses);
});
app.Run();

public sealed class SchoolContext(DbContextOptions<SchoolContext> options)
    : DbContext(options)
{
    public DbSet<Course> Courses => Set<Course>();
}

public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public int LessonCount { get; set; }
}

public sealed record CourseSummary(int Id, string Title, int LessonCount);
~~~

Add the SQLite provider package and a `School` connection string before running this code. The endpoint projects entities into a public response shape and passes cancellation to the asynchronous query.

**Why this is a solution:** the provider and context are registered through dependency injection, the query is asynchronous and read-only, and the response contains only the fields needed by the API client.

## Chapter recap

- EF Core maps C# models to relational database operations.
- Install the provider package that matches the chosen database and EF Core version.
- Register a scoped `DbContext` using configuration.
- Use async queries, and use no-tracking for read-only operations.
- Use migrations for evolving schemas and protect connection credentials.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
