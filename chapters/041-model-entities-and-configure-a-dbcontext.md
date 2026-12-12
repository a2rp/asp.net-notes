# Chapter 041 - Model Entities and Configure a DbContext

An EF Core entity is a C# object that EF Core can map to a database row. The `DbContext` describes the session with the database, contains entity sets, tracks changes, and saves those changes. Model configuration tells EF Core how the C# model relates to the database schema.

A good entity model has clear names and types. A context should represent one unit of work, such as one web request or a deliberate background operation. Do not share a context concurrently across requests.

## Define an entity

A basic course entity can use conventions for its primary key:

~~~csharp
public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public int LessonCount { get; set; }
    public decimal Price { get; set; }
}
~~~

EF Core recognizes `Id` or `CourseId` as a key by convention. A public settable property is generally mapped unless it is ignored or configured otherwise. Use nullable reference types to make optionality clear in the C# model, and configure the database rules intentionally.

An entity is not automatically a safe API response. Map it to a response DTO before returning it to a client. The database model and the public contract have different responsibilities.

## Create a DbContext

A context exposes sets and can configure the model:

~~~csharp
using Microsoft.EntityFrameworkCore;

public sealed class SchoolContext(DbContextOptions<SchoolContext> options)
    : DbContext(options)
{
    public DbSet<Course> Courses => Set<Course>();
    public DbSet<Lesson> Lessons => Set<Lesson>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Course>(entity =>
        {
            entity.Property(course => course.Title)
                .IsRequired()
                .HasMaxLength(120);

            entity.Property(course => course.Price)
                .HasPrecision(10, 2);
        });

        modelBuilder.Entity<Lesson>(entity =>
        {
            entity.Property(lesson => lesson.Title)
                .IsRequired()
                .HasMaxLength(160);
        });
    }
}

public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public decimal Price { get; set; }
    public ICollection<Lesson> Lessons { get; set; } = new List<Lesson>();
}

public sealed class Lesson
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public int CourseId { get; set; }
    public Course? Course { get; set; }
}
~~~

`OnModelCreating` uses the Fluent API to configure properties. It is useful for constraints, relationships, indexes, and details that attributes cannot express cleanly. Keep configuration focused and move it to separate configuration classes when the model becomes large.

## Register context options

The app configures a database provider in `Program.cs` and registers the context:

~~~csharp
var connectionString = builder.Configuration.GetConnectionString("School")
    ?? throw new InvalidOperationException("Missing connection string.");

builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlite(connectionString));
~~~

The provider and connection string are options for the context. Tests can register the context with a test database configuration. Production configuration should use protected secrets and the intended provider.

## Understand change tracking

When EF Core loads an entity with a tracking query, it records the entity's state. If a property changes, `SaveChangesAsync` detects that change and sends an update:

~~~csharp
var course = await db.Courses.SingleAsync(item => item.Id == id, cancellationToken);
course.Title = "Updated course title";
await db.SaveChangesAsync(cancellationToken);
~~~

New entities can be added through a `DbSet`:

~~~csharp
var course = new Course { Title = "Database Basics", Price = 19.95m };
db.Courses.Add(course);
await db.SaveChangesAsync(cancellationToken);
~~~

Read-only queries can use `AsNoTracking` to avoid keeping entity state:

~~~csharp
var courses = await db.Courses
    .AsNoTracking()
    .OrderBy(course => course.Title)
    .ToListAsync(cancellationToken);
~~~

If an entity is loaded with no tracking and later changed, EF Core will not automatically know that it should update the row. Attach or reload it deliberately, or use a tracking query for a normal update workflow.

## Choose configuration methods

The Fluent API is expressive and centralized. Data annotations such as `[MaxLength]` and `[Required]` can communicate simple rules directly on a property. Avoid duplicating conflicting rules in attributes and Fluent configuration. If both exist, know which configuration takes precedence.

For a type-level configuration:

~~~csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class CourseConfiguration : IEntityTypeConfiguration<Course>
{
    public void Configure(EntityTypeBuilder<Course> builder)
    {
        builder.ToTable("Courses");
        builder.HasKey(course => course.Id);
        builder.Property(course => course.Title)
            .IsRequired()
            .HasMaxLength(120);
        builder.Property(course => course.Price)
            .HasPrecision(10, 2);
    }
}
~~~

Apply configurations from the context:

~~~csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfiguration(new CourseConfiguration());
}
~~~

You can also apply all configurations from an assembly. Explicit application makes the model easier to inspect when learning. Separate configuration files reduce clutter as the number of entity types grows.

## Configure keys and indexes

A key uniquely identifies an entity. A primary key is required for EF Core to track entity instances. A unique index can enforce uniqueness in the database:

~~~csharp
modelBuilder.Entity<Course>()
    .HasIndex(course => course.Slug)
    .IsUnique();
~~~

An index can improve lookups and ordering but adds storage and update cost. Add indexes based on query patterns and verify with measurements. Application validation can give a friendly message, while the database constraint protects against concurrent duplicate writes.

## Keep contexts scoped and use async calls

A context is not thread-safe. Do not start parallel operations on one `DbContext` instance. If a request needs independent concurrent database operations, create separate contexts with appropriate factory support or combine the work into a query that does not need parallel contexts.

Use asynchronous EF Core calls for I/O, such as `ToListAsync` and `SaveChangesAsync`. Do not block using `.Result` or `.Wait()`. Pass cancellation tokens so work can stop when the request is cancelled.

## Exercises with answers

1. **What does a `DbContext` do?**
   Answer: It represents a database session, exposes entity sets, tracks changes, and saves updates.

2. **What property names are commonly recognized as a primary key by convention?**
   Answer: `Id` or the entity name followed by `Id`, such as `CourseId`.

3. **When is `AsNoTracking` useful?**
   Answer: For read-only queries that do not need change tracking.

4. **What does `SaveChangesAsync` do after a tracked entity is modified?**
   Answer: It sends the corresponding update to the database and saves pending changes.

5. **Can a `DbContext` be used concurrently by multiple tasks?**
   Answer: No. A context instance is not thread-safe.

6. **Why add a unique database index if the application already checks duplicates?**
   Answer: A database constraint protects the rule when concurrent requests race.

7. **Where can model configuration be placed?**
   Answer: In `OnModelCreating`, configuration classes, or suitable data annotations, used consistently.

## Solved coding challenge: configure a workshop model

Create a `Workshop` entity with a primary key, a required title up to 100 characters, and a maximum seat count from the application's perspective. Configure the model with Fluent API and add a unique code index.

~~~csharp
public sealed class Workshop
{
    public int Id { get; set; }
    public string Code { get; set; } = "";
    public string Title { get; set; } = "";
    public int SeatLimit { get; set; }
}

public sealed class WorkshopConfiguration : IEntityTypeConfiguration<Workshop>
{
    public void Configure(EntityTypeBuilder<Workshop> builder)
    {
        builder.HasKey(workshop => workshop.Id);
        builder.Property(workshop => workshop.Code)
            .IsRequired()
            .HasMaxLength(20);
        builder.HasIndex(workshop => workshop.Code).IsUnique();
        builder.Property(workshop => workshop.Title)
            .IsRequired()
            .HasMaxLength(100);
        builder.Property(workshop => workshop.SeatLimit)
            .IsRequired();
    }
}

public sealed class SchoolContext(DbContextOptions<SchoolContext> options)
    : DbContext(options)
{
    public DbSet<Workshop> Workshops => Set<Workshop>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfiguration(new WorkshopConfiguration());
    }
}
~~~

The application should also validate that `SeatLimit` is positive before saving. The unique index enforces distinct codes in the database even when two requests attempt to add the same code at nearly the same time.

**Why this is a solution:** the configuration declares the primary key, required fields, maximum lengths, and uniqueness constraint in one explicit place.

## Chapter recap

- Entities represent database-mapped data; the context manages a unit of work.
- Use conventions for simple mappings and Fluent API for explicit rules.
- Tracking supports updates; no-tracking queries suit read-only work.
- Context instances are scoped and not thread-safe.
- Database constraints protect important rules under concurrent requests.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
