# Chapter 047 - Organize Services and Application Layers

As an application grows, placing every rule in controllers and every query in endpoints makes changes difficult. Layers organize code by responsibility. A small ASP.NET Core application can begin with a few folders and services; a larger system may use separate projects for the web boundary, application behavior, domain model, and infrastructure.

Layering is useful when it clarifies dependencies and keeps business behavior testable. Do not add projects and abstractions just to imitate a diagram. Choose the simplest structure that lets the team find and change behavior safely.

## Understand common responsibilities

A practical layered application may contain:

- **Web/API layer:** receives HTTP requests, binds and validates input, applies authentication and authorization, and returns responses.
- **Application layer:** coordinates use cases such as creating a course or enrolling a member.
- **Domain layer:** represents core business concepts and rules that should not depend on ASP.NET Core or a database provider.
- **Infrastructure layer:** implements data access, external service clients, file storage, and other technical details.

A smaller application may put these in folders rather than separate projects. The important part is a clear direction of dependency: HTTP and storage details should not become the definition of the business rules.

## Use a service for an application operation

A controller should coordinate the request and response, while an application service performs the use case:

~~~csharp
public interface ICourseService
{
    Task<CourseSummary?> GetAsync(int id, CancellationToken cancellationToken);
    Task<CourseSummary> CreateAsync(CreateCourseInput input, CancellationToken cancellationToken);
}

public sealed class CourseService(SchoolContext db) : ICourseService
{
    public async Task<CourseSummary?> GetAsync(
        int id,
        CancellationToken cancellationToken)
    {
        return await db.Courses
            .AsNoTracking()
            .Where(course => course.Id == id)
            .Select(course => new CourseSummary(course.Id, course.Title))
            .SingleOrDefaultAsync(cancellationToken);
    }

    public async Task<CourseSummary> CreateAsync(
        CreateCourseInput input,
        CancellationToken cancellationToken)
    {
        var course = new Course { Title = input.Title.Trim() };
        db.Courses.Add(course);
        await db.SaveChangesAsync(cancellationToken);
        return new CourseSummary(course.Id, course.Title);
    }
}

public sealed record CreateCourseInput(string Title);
public sealed record CourseSummary(int Id, string Title);
~~~

The service owns the application operation. The controller can map a missing result to 404 and a created result to 201. Validation of HTTP shape can happen at the boundary, while domain invariants must still be enforced by the application or domain logic.

An interface is useful when it defines a meaningful boundary, supports a test double, or has multiple implementations. Do not create one interface for every class automatically if it provides no useful separation.

## Register services with dependency injection

ASP.NET Core's dependency injection container creates services and supplies them where needed:

~~~csharp
builder.Services.AddScoped<ICourseService, CourseService>();
builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlite(connectionString));
~~~

A scoped service is created for a request scope, which commonly fits a service that uses a scoped `DbContext`. A singleton should not capture a scoped dependency. A transient service is created each time it is requested. Select lifetimes based on state and dependencies.

Constructor injection makes required dependencies visible. Avoid service locator patterns that call `IServiceProvider.GetService` deep inside business code. Resolve services at well-defined application boundaries.

## Keep API models separate from domain entities

A request DTO is shaped for client input. A domain entity represents business data and rules. A response DTO is shaped for output. They may share simple fields, but they should not be forced into one type.

For example, an enrollment request might contain a course id, while a domain operation also needs the authenticated member id and current registration state. The application service should derive the member id from trusted identity and verify the business rules rather than accepting arbitrary ownership data from the request.

Mapping can be manual for a small app:

~~~csharp
var response = new CourseSummary(course.Id, course.Title);
~~~

For repetitive complex mapping, use a dedicated mapper or mapping tool. Keep mappings explicit enough that security-sensitive fields are not copied accidentally.

## Organize by feature when it helps

Traditional folders group controllers, models, and services by technical type. Feature folders group the files used by one capability:

~~~text
Features/
  Courses/
    CoursesController.cs
    CreateCourseInput.cs
    CourseService.cs
    CourseSummary.cs
  Enrollments/
    EnrollmentsController.cs
    EnrollmentService.cs
Infrastructure/
  SchoolContext.cs
~~~

This can make related files easier to locate. It is not the only valid structure. A small project can use `Controllers`, `Models`, and `Services` folders until the feature count makes navigation difficult.

## Make boundaries testable

A controller test can replace an application service with a fake and verify status mapping. A service test can verify business decisions. A database integration test can verify EF Core queries and constraints with the real provider.

Do not mock EF Core internals so heavily that tests only repeat implementation details. Test at the boundary that matters. Use unit tests for deterministic business rules and integration tests for database behavior.

## Avoid common architecture problems

- **Fat controllers:** move reusable operations and rules to services.
- **Anemic service wrappers:** do not create a service that only forwards every EF method without adding a use case or boundary.
- **Too many abstractions:** add interfaces where they solve a real change or testability need.
- **Shared mutable static state:** it is unsafe for concurrent web requests and does not persist reliably.
- **Business rules in views:** prepare data and enforce rules outside the presentation layer.
- **Infrastructure leaking inward:** keep provider-specific details from defining public API contracts.

## Exercises with answers

1. **Which layer handles HTTP status codes and request binding?**
   Answer: The web or API layer.

2. **Where should a use case such as course enrollment be coordinated?**
   Answer: In an application service or equivalent application layer.

3. **Why separate a request DTO from a database entity?**
   Answer: To limit accepted fields and keep the API contract independent of persistence details.

4. **Which DI lifetime commonly fits a service that uses a scoped DbContext?**
   Answer: Scoped.

5. **Should every concrete class automatically have an interface?**
   Answer: No. Use an interface when it creates a meaningful boundary or alternative.

6. **Why should an enrollment endpoint not trust a submitted member id?**
   Answer: The caller could impersonate another member. Derive identity from trusted authentication and check authorization.

7. **Which tests verify database-provider behavior?**
   Answer: Integration tests using the intended provider or an equivalent database environment.

## Solved coding challenge: move logic out of a controller

Design a service that creates a course after validating the title, and show a controller action that maps the result to an HTTP response.

~~~csharp
public interface ICourseService
{
    Task<CourseSummary> CreateAsync(string title, CancellationToken cancellationToken);
}

public sealed class CourseService(SchoolContext db) : ICourseService
{
    public async Task<CourseSummary> CreateAsync(
        string title,
        CancellationToken cancellationToken)
    {
        var normalizedTitle = title.Trim();
        if (normalizedTitle.Length is < 3 or > 120)
        {
            throw new ArgumentException("Title must contain 3 to 120 characters.");
        }

        var course = new Course { Title = normalizedTitle };
        db.Courses.Add(course);
        await db.SaveChangesAsync(cancellationToken);
        return new CourseSummary(course.Id, course.Title);
    }
}

[ApiController]
[Route("api/courses")]
public sealed class CoursesController(ICourseService courses) : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<CourseSummary>> Create(
        CreateCourseRequest input,
        CancellationToken cancellationToken)
    {
        var created = await courses.CreateAsync(input.Title, cancellationToken);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpGet("{id:int}")]
    public IActionResult GetById(int id) => NotFound();
}

public sealed record CreateCourseRequest(string Title);
public sealed record CourseSummary(int Id, string Title);
~~~

In a full implementation, define a domain result or validator rather than letting an `ArgumentException` escape for expected invalid input. `[ApiController]` handles annotation validation before the action, and the service enforces application rules before saving.

**Why this is a solution:** the controller stays focused on HTTP behavior while the service validates and persists the use case. Both boundaries can be tested independently.

## Chapter recap

- Organize code by responsibility and keep dependencies flowing toward application behavior.
- Use services to coordinate reusable application operations.
- Keep request, domain, persistence, and response models distinct when their purposes differ.
- Register dependencies with lifetimes that match their state and dependencies.
- Add abstractions and projects when they clarify a real boundary.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
