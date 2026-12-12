# Chapter 039 - Choose a Data Access Approach

A web application needs a way to save and retrieve information. Data access code connects application operations to a storage system. The best approach depends on the data model, query needs, team experience, performance goals, and operational environment.

For a relational database, common .NET choices include Entity Framework Core, a lightweight SQL mapper, and direct ADO.NET commands. Other kinds of data stores may use their own drivers and query models.

## Start with the data and use cases

Before choosing a library, answer these questions:

- Is the data relational, document-oriented, key-value, or something else?
- Does the application need relationships, transactions, and constraints?
- Are queries simple CRUD operations or highly specialized reports?
- Does the team need schema migrations and strong model integration?
- What are the latency, throughput, and deployment requirements?
- How will backups, monitoring, access control, and recovery work?

Choose the storage design that fits the application's access patterns. Do not choose a database only because its name is familiar or because a framework can connect to it.

## Entity Framework Core

Entity Framework Core is an object-relational mapper. It lets an application work with C# entity classes and LINQ while translating many operations into database queries. It supports change tracking, relationships, transactions, and migrations through provider packages.

A simplified context might look like:

~~~csharp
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

EF Core works well for many application CRUD patterns and domain models. It can also issue inefficient queries if the developer loads too much data, performs repeated round trips, or fails to inspect generated SQL when performance matters. An ORM does not remove the need to understand the database.

## SQL mapper and direct SQL

A lightweight SQL mapper lets developers write SQL while mapping result rows to C# types. This can be useful for precise queries, reports, or teams that want more control over SQL. The application must still parameterize values and manage connections and transactions correctly.

Direct ADO.NET provides low-level control through database connections, commands, and readers. It can be appropriate for specialized code, but it requires more manual handling and can become repetitive.

No approach makes unsafe SQL safe automatically. Never concatenate untrusted values into a SQL statement. Use parameterized queries and least-privilege database credentials.

## Use a provider abstraction

EF Core interacts with a database through a provider. Configuration and package choice depend on the database and target framework. A typical registration has a connection string and provider:

~~~csharp
builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("School")));
~~~

This example assumes the required provider package and namespace are installed. Other relational engines use their own provider. Choose a supported provider and confirm that it implements the database features the application needs.

A connection string contains access details and should be supplied through secure configuration, not committed with real credentials. Use a local development secret mechanism for developer credentials and a managed secret store or protected environment configuration for deployment.

## Keep application code independent where useful

A service can own a data access operation:

~~~csharp
public interface ICourseCatalog
{
    Task<CourseSummary?> GetAsync(int id, CancellationToken cancellationToken);
}

public sealed class CourseCatalog(SchoolContext db) : ICourseCatalog
{
    public async Task<CourseSummary?> GetAsync(int id, CancellationToken cancellationToken)
    {
        return await db.Courses
            .Where(course => course.Id == id)
            .Select(course => new CourseSummary(course.Id, course.Title, course.LessonCount))
            .SingleOrDefaultAsync(cancellationToken);
    }
}

public sealed record CourseSummary(int Id, string Title, int LessonCount);
~~~

The controller or endpoint depends on the application service, not on low-level connection details. This makes request handling easier to test and keeps query operations in a focused place.

Do not add a generic repository layer automatically on top of EF Core. `DbContext` already provides unit-of-work and repository-like behavior. An abstraction is useful when it creates a meaningful boundary, supports a real alternative, or keeps complex domain operations coherent. A thin wrapper that merely renames every EF method adds maintenance without much benefit.

## Understand transactions and consistency

A transaction groups related database changes so they succeed or fail together. Use one when an operation updates several related records that must remain consistent. The database should also enforce important constraints such as unique keys and foreign keys.

Do not hold database transactions open while waiting for a user or a slow remote service. Keep transactions focused and short. If a workflow spans multiple services, use a design appropriate for distributed operations rather than assuming one local transaction can cover everything.

## Think about performance and lifetime

Database connections are expensive resources and should be opened and closed through the provider's managed patterns. EF Core contexts are usually registered with a scoped lifetime per web request. Do not share a `DbContext` across concurrent requests or use it as a singleton.

Use asynchronous calls for database I/O. Project only the fields you need, apply filters and paging in the database, and avoid unnecessary eager loading. Measure actual performance before optimizing, then inspect queries and indexes when a query is slow.

## Plan tests around the data boundary

Unit tests can test business behavior using a fake service when the goal is to isolate application logic. Integration tests should exercise the real data access configuration against an appropriate test database when query translation, constraints, and migrations matter.

An in-memory substitute may not behave exactly like a relational provider. Do not assume an in-memory test proves that database constraints or SQL translation work. Choose a test strategy that verifies the behavior you rely on.

## Exercises with answers

1. **What does an ORM do?**
   Answer: It maps between application objects and relational database operations.

2. **Does using an ORM mean developers can ignore SQL and indexes?**
   Answer: No. Developers still need to understand queries and database performance.

3. **How should untrusted values be added to raw SQL?**
   Answer: Through parameters, never by concatenating them into the SQL string.

4. **What is a transaction for?**
   Answer: It groups related database operations so they are committed or rolled back together.

5. **Why should a `DbContext` not be a singleton?**
   Answer: It is not designed for concurrent access across requests and can retain tracked state too long.

6. **Is a generic repository always required on top of EF Core?**
   Answer: No. Add an abstraction when it provides a useful boundary rather than merely forwarding every method.

7. **Why might integration tests use a real relational provider?**
   Answer: To verify SQL translation, relational constraints, migrations, and provider behavior that an in-memory substitute may not reproduce.

## Solved coding challenge: select an approach for a course catalog

A learning app stores courses and lessons with foreign-key relationships. It needs CRUD screens, validation, and a few paged search queries. Pick an approach and show a simple service boundary.

~~~csharp
public interface ICourseCatalog
{
    Task<IReadOnlyList<CourseRow>> SearchAsync(
        string? term,
        int page,
        int pageSize,
        CancellationToken cancellationToken);
}

public sealed class EfCourseCatalog(SchoolContext db) : ICourseCatalog
{
    public async Task<IReadOnlyList<CourseRow>> SearchAsync(
        string? term,
        int page,
        int pageSize,
        CancellationToken cancellationToken)
    {
        page = Math.Max(page, 1);
        pageSize = Math.Clamp(pageSize, 1, 100);
        var query = db.Courses.AsNoTracking();

        if (!string.IsNullOrWhiteSpace(term))
        {
            var search = term.Trim();
            query = query.Where(course => course.Title.Contains(search));
        }

        return await query
            .OrderBy(course => course.Title)
            .ThenBy(course => course.Id)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .Select(course => new CourseRow(course.Id, course.Title))
            .ToListAsync(cancellationToken);
    }
}

public sealed record CourseRow(int Id, string Title);
~~~

For this scenario, EF Core is a reasonable starting point because the app has relational entities, standard CRUD screens, and LINQ paging. The service boundary keeps query behavior out of the controller. If a specialized report needs SQL tuning, that one operation can use a SQL-focused approach without changing the whole app.

**Why this is a solution:** it chooses a tool that matches the relational model, uses a focused application boundary, bounds paging, and projects only needed fields.

## Chapter recap

- Choose data access based on data shape, queries, transactions, and team needs.
- EF Core is useful for object-relational CRUD but does not eliminate database knowledge.
- SQL tools provide control but still require parameterized queries and careful resource handling.
- Keep contexts scoped, calls asynchronous, and transactions short.
- Test with a strategy that verifies the database behavior the application depends on.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
