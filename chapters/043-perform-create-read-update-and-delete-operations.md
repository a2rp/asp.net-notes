# Chapter 043 - Perform Create, Read, Update, and Delete Operations

Create, Read, Update, and Delete operations, often shortened to CRUD, are the core ways an application manages records. EF Core provides entity sets and asynchronous methods for these operations. An ASP.NET endpoint or controller should validate input, call an application service, and return a response that matches the outcome.

This chapter uses a `Course` entity with an id, title, and lesson count. A real app should use migrations to create the table and a database provider configured in the context.

## Create a record

Create an entity, add it to the context, and save changes:

~~~csharp
public async Task<CourseSummary> CreateAsync(
    CreateCourseInput input,
    CancellationToken cancellationToken)
{
    var course = new Course
    {
        Title = input.Title.Trim(),
        LessonCount = input.LessonCount
    };

    db.Courses.Add(course);
    await db.SaveChangesAsync(cancellationToken);

    return new CourseSummary(course.Id, course.Title, course.LessonCount);
}

public sealed record CreateCourseInput(string Title, int LessonCount);
public sealed record CourseSummary(int Id, string Title, int LessonCount);
~~~

The database usually generates the key, and `SaveChangesAsync` writes the row. After saving, the entity contains its generated id. Validate length and numeric ranges before creating the entity, and enforce important constraints in the database too.

Do not trust client-provided fields such as creation timestamps, owner ids, or publication flags. Set them based on server rules and the authenticated user's identity.

## Read one record or a collection

A query can retrieve one record:

~~~csharp
var course = await db.Courses
    .AsNoTracking()
    .Where(item => item.Id == id)
    .Select(item => new CourseSummary(item.Id, item.Title, item.LessonCount))
    .SingleOrDefaultAsync(cancellationToken);
~~~

`SingleOrDefaultAsync` returns a default value when there is no matching record and throws if more than one row matches. Use it when the key or filter is expected to be unique. For a collection, apply filtering, ordering, and paging before materializing the results:

~~~csharp
var courses = await db.Courses
    .AsNoTracking()
    .OrderBy(item => item.Title)
    .ThenBy(item => item.Id)
    .Take(50)
    .Select(item => new CourseSummary(item.Id, item.Title, item.LessonCount))
    .ToListAsync(cancellationToken);
~~~

Project into response models instead of returning tracked entities directly. This limits fields and prevents accidental serialization of navigation properties.

## Update a record

Load the existing entity as tracked, change allowed fields, and save:

~~~csharp
public async Task<CourseSummary?> UpdateAsync(
    int id,
    UpdateCourseInput input,
    CancellationToken cancellationToken)
{
    var course = await db.Courses.SingleOrDefaultAsync(
        item => item.Id == id,
        cancellationToken);

    if (course is null)
    {
        return null;
    }

    course.Title = input.Title.Trim();
    course.LessonCount = input.LessonCount;
    await db.SaveChangesAsync(cancellationToken);

    return new CourseSummary(course.Id, course.Title, course.LessonCount);
}

public sealed record UpdateCourseInput(string Title, int LessonCount);
~~~

This approach changes only the fields explicitly assigned. Avoid attaching an object created from request input and calling `Update` on it without care. That can mark every property modified and overwrite data the caller should not control.

If the entity was loaded with `AsNoTracking`, it is not tracked for automatic update. Either query it with tracking for an update, or attach a carefully validated entity and mark only intended properties.

## Delete a record

Load the record, return a missing result if it does not exist, then remove and save:

~~~csharp
public async Task<bool> DeleteAsync(int id, CancellationToken cancellationToken)
{
    var course = await db.Courses.SingleOrDefaultAsync(
        item => item.Id == id,
        cancellationToken);

    if (course is null)
    {
        return false;
    }

    db.Courses.Remove(course);
    await db.SaveChangesAsync(cancellationToken);
    return true;
}
~~~

The endpoint can map the boolean to an HTTP result:

~~~csharp
app.MapDelete("/api/courses/{id:int}", async (
    int id,
    ICourseService courses,
    CancellationToken cancellationToken) =>
{
    var deleted = await courses.DeleteAsync(id, cancellationToken);
    return deleted ? Results.NoContent() : Results.NotFound();
});
~~~

When related rows exist, decide whether deletion is restricted, cascaded, or represented as a soft delete. Configure and test the behavior deliberately. Deleting a parent can remove child data if cascading deletes are configured.

## Use transactions for multi-step changes

`SaveChanges` applies tracked changes in a transaction for relational providers when supported. A single save with several related changes is generally atomic. If an operation needs multiple saves or other transactional SQL steps, consider an explicit transaction and keep it short.

Do not hold a transaction open while making a slow HTTP call or waiting for user input. For cross-service workflows, use an appropriate distributed workflow rather than assuming one database transaction controls every system.

## Handle concurrent updates

Two users can load the same record, edit it, and save. Without a concurrency check, the later update may overwrite the earlier one. A concurrency token, such as a row version where supported, lets the application detect conflicting writes and decide how to resolve them.

When a `DbUpdateConcurrencyException` occurs, do not blindly retry the same stale values. Reload the current data, show the conflict, or apply a safe merge policy. The user should not silently lose another user's update.

## Map CRUD outcomes to HTTP

A REST-style API often uses:

- POST create: 201 with a resource location and response body.
- GET read: 200 with the resource or 404 if it is missing.
- PUT/PATCH update: 200 with the updated value or 204 without a body; 404 if missing.
- DELETE: 204 after removal or 404 if missing, according to the documented contract.
- Invalid input: 400 with validation details.
- State conflict: 409 when the operation conflicts with current data.

Keep the contract consistent across related endpoints. Do not return a database exception directly to the client.

## Exercises with answers

1. **What method writes pending EF Core changes?**
   Answer: `SaveChangesAsync` or its synchronous equivalent.

2. **Why use a tracking query for a straightforward update?**
   Answer: EF Core tracks the loaded entity and detects the properties changed before saving.

3. **Why is calling `Update` on a request-shaped entity risky?**
   Answer: It may mark fields the user must not edit as modified and overwrite server-owned data.

4. **What can `AsNoTracking` improve?**
   Answer: It avoids tracking state for read-only query results.

5. **What should happen if a requested record is absent during update?**
   Answer: Return a missing result, commonly mapped to 404.

6. **Why can a concurrency token be useful?**
   Answer: It detects when another operation changed the row since it was read.

7. **Should an application hold a transaction open while calling a slow remote service?**
   Answer: Usually no. Keep database transactions short and design cross-service workflows separately.

## Solved coding challenge: update a course safely

Implement an update operation that changes only title and lesson count. Return null if the record is not found and return a response DTO after saving.

~~~csharp
public async Task<CourseSummary?> UpdateCourseAsync(
    int id,
    UpdateCourseInput input,
    CancellationToken cancellationToken)
{
    if (string.IsNullOrWhiteSpace(input.Title) || input.LessonCount < 0)
    {
        throw new ArgumentException("Course input is invalid.");
    }

    var course = await db.Courses.SingleOrDefaultAsync(
        item => item.Id == id,
        cancellationToken);

    if (course is null)
    {
        return null;
    }

    course.Title = input.Title.Trim();
    course.LessonCount = input.LessonCount;
    await db.SaveChangesAsync(cancellationToken);

    return new CourseSummary(course.Id, course.Title, course.LessonCount);
}

public sealed record UpdateCourseInput(string Title, int LessonCount);
public sealed record CourseSummary(int Id, string Title, int LessonCount);
~~~

The endpoint should validate input into a 400 response rather than expose the `ArgumentException`. It should map `null` to 404 and a returned summary to 200 or 204 according to the API contract.

**Why this is a solution:** it validates before writing, loads a tracked record, modifies only allowed fields, saves asynchronously, and reports a missing record distinctly.

## Chapter recap

- CRUD operations use `Add`, queries, tracked updates, `Remove`, and `SaveChangesAsync`.
- Validate input and map client data only to fields the caller may change.
- Return DTOs, not persistence entities.
- Use transactions for related database writes and handle concurrency deliberately.
- Translate expected data outcomes to clear HTTP statuses.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
