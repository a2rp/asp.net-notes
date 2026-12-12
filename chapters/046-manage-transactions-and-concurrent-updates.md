# Chapter 046 - Manage Transactions and Concurrent Updates

Transactions and concurrency controls protect data when several database operations or users interact at the same time. A transaction makes a set of related writes succeed or fail together. Concurrency handling detects when another operation changed data after it was read.

Use the database for guarantees that must hold even when multiple application instances or other tools write at once. Application checks improve user messages, but database constraints and transactions protect the final data state.

## Understand atomicity

A transaction is atomic: either its operations are committed together or rolled back together. If a single `SaveChangesAsync` writes several tracked changes through a relational provider, EF Core normally wraps those changes in a transaction when the provider supports it.

~~~csharp
var course = new Course { Title = "Data Basics" };
var lesson = new Lesson { Title = "First Query", Course = course };

db.Courses.Add(course);
db.Lessons.Add(lesson);
await db.SaveChangesAsync(cancellationToken);
~~~

Both inserts are saved as part of the same save operation. If a later statement fails, the relational transaction prevents a half-completed set of writes. Provider behavior and transaction support vary, so test against the actual provider.

## Use an explicit transaction for multiple saves

An explicit transaction is useful when a workflow must execute multiple database steps as one unit:

~~~csharp
await using var transaction = await db.Database.BeginTransactionAsync(cancellationToken);
try
{
    var order = new Order { CustomerId = customerId, Status = "Pending" };
    db.Orders.Add(order);
    await db.SaveChangesAsync(cancellationToken);

    db.OrderEvents.Add(new OrderEvent
    {
        OrderId = order.Id,
        EventName = "Created"
    });
    await db.SaveChangesAsync(cancellationToken);

    await transaction.CommitAsync(cancellationToken);
}
catch
{
    await transaction.RollbackAsync(cancellationToken);
    throw;
}
~~~

The example has two saves but commits them together. Use `await using` so the transaction is disposed. Do not catch and swallow an exception after rollback. Let the owning layer log or translate the failure.

Keep a database transaction short. Do not wait for a user, make a slow external HTTP request, or perform unrelated work while holding locks. For a workflow that spans a database and external service, use an outbox or other distributed workflow pattern rather than assuming one local transaction controls both.

## Detect lost updates with a concurrency token

Imagine two staff members load the same course. Both edit it. If each saves without checking, the later save may overwrite the earlier one. A concurrency token lets EF Core compare the value originally read with the value currently stored.

On a provider that supports row-version columns, a SQL Server-style entity can use:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";

    [Timestamp]
    public byte[] RowVersion { get; set; } = [];
}
~~~

The provider manages the row version. When the row changed since it was loaded, `SaveChangesAsync` can throw `DbUpdateConcurrencyException`. Provider support and configuration differ. Other providers can use an application-managed token, such as a GUID that changes on every update.

An application-managed concurrency token can be configured explicitly:

~~~csharp
modelBuilder.Entity<Course>()
    .Property(course => course.Version)
    .IsConcurrencyToken();
~~~

Before saving an update, assign a new version value. EF Core includes the original token in the update condition. If no row matches, a concurrency exception indicates that the data changed or was removed.

## Handle a concurrency conflict

Choose a policy based on the data:

- Ask the user to reload and review the latest values.
- Merge non-conflicting fields and ask about conflicting fields.
- Retry only if the operation can be safely recomputed from current state.
- Return a conflict response such as 409 for an API when the client should resolve it.

~~~csharp
try
{
    await db.SaveChangesAsync(cancellationToken);
}
catch (DbUpdateConcurrencyException)
{
    return Results.Conflict(new
    {
        error = "The record changed. Reload it and try again."
    });
}
~~~

Do not automatically retry the same stale update without reloading. That would simply overwrite the newer version and defeat the concurrency check.

For an API that accepts an `ETag` and `If-Match` header, a stale version can be reported using a precondition failure. The exact HTTP contract should be documented. A 409 conflict is a common simpler choice when the API does not use HTTP preconditions.

## Use constraints to prevent races

An application may check whether an email address is already used before inserting it. Two requests can both pass that check before either saves. A unique database index is the final protection:

~~~csharp
modelBuilder.Entity<Member>()
    .HasIndex(member => member.NormalizedEmail)
    .IsUnique();
~~~

Catch the provider's unique-constraint failure at an appropriate layer and return a safe conflict or validation message. Keep the database constraint even if there is a friendly pre-check.

Transactions and concurrency tokens solve different problems. A transaction groups a set of writes. A concurrency token detects that a row changed since it was read. A database unique constraint prevents duplicate values across competing writes.

## Choose isolation with care

Transaction isolation controls what concurrent transactions can observe. Stronger isolation may reduce anomalies but can increase locks, blocking, or serialization failures. Use the provider's default unless the business requirement calls for a different level, then test under realistic concurrency.

Do not use a transaction as a substitute for proper constraints. Do not assume an in-memory test reproduces production locking behavior.

## Exercises with answers

1. **What property does a transaction provide?**
   Answer: Atomicity for the operations grouped in the transaction: they commit together or roll back together.

2. **Does every single `SaveChangesAsync` need a manually opened transaction?**
   Answer: Usually no. EF Core normally uses a transaction for a relational save operation when supported.

3. **What does `DbUpdateConcurrencyException` indicate?**
   Answer: The expected row was not updated because it changed or disappeared since it was read.

4. **Why is retrying the same stale update unsafe?**
   Answer: It may overwrite changes that another user just made.

5. **How does a unique index help with two simultaneous insert requests?**
   Answer: The database enforces uniqueness even if both requests pass an earlier application check.

6. **Should a database transaction stay open during a slow external HTTP call?**
   Answer: Usually no. It can hold locks and increase contention while waiting.

7. **How do transactions and concurrency tokens differ?**
   Answer: A transaction groups writes; a concurrency token detects intervening changes to data.

## Solved coding challenge: prevent a stale course update

Configure a version token and return a conflict response when another update wins first. This example uses a GUID managed by the application:

~~~csharp
public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public Guid Version { get; set; } = Guid.NewGuid();
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Course>()
        .Property(course => course.Version)
        .IsConcurrencyToken();
}

app.MapPut("/api/courses/{id:int}", async (
    int id,
    UpdateCourseRequest input,
    SchoolContext db,
    CancellationToken cancellationToken) =>
{
    var course = await db.Courses.SingleOrDefaultAsync(
        item => item.Id == id,
        cancellationToken);
    if (course is null)
    {
        return Results.NotFound();
    }

    course.Title = input.Title.Trim();
    course.Version = Guid.NewGuid();

    try
    {
        await db.SaveChangesAsync(cancellationToken);
        return Results.Ok(new { course.Id, course.Title, course.Version });
    }
    catch (DbUpdateConcurrencyException)
    {
        return Results.Conflict(new { error = "Reload the course before updating it." });
    }
});

record UpdateCourseRequest(string Title);
~~~

The request would normally include the version it originally read so the server can compare it with the stored version. EF Core uses the original tracked value in the update condition. A conflict response asks the client to reload instead of silently overwriting the newer state.

**Why this is a solution:** the version property is configured as a concurrency token, it changes with the update, and a conflicting save maps to 409 rather than erasing another user's work.

## Chapter recap

- Use transactions for related database writes that must succeed together.
- Keep transactions short and avoid external waits inside them.
- Use concurrency tokens to detect stale updates and choose a user-aware resolution.
- Use database constraints to protect uniqueness and relationships under races.
- Test concurrency behavior with the actual database provider.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
