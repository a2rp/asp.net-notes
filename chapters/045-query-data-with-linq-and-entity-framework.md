# Chapter 045 - Query Data with LINQ and Entity Framework

LINQ lets C# code describe operations over collections. With EF Core, many LINQ expressions are translated into database queries. The database can then filter, sort, join, and page rows without loading the entire table into application memory.

A LINQ query against `IQueryable<T>` is usually a description until it is executed by a terminal operation such as `ToListAsync`, `SingleAsync`, or `CountAsync`. This deferred execution lets EF Core compose filters before sending the query.

## Filter rows with Where

Use `Where` to narrow the query:

~~~csharp
var query = db.Courses
    .Where(course => course.LessonCount >= 5);

var courses = await query.ToListAsync(cancellationToken);
~~~

The database can apply the filter and return only matching rows. In contrast, calling `ToListAsync` before filtering loads all rows first:

~~~csharp
// Avoid for a large table because it loads every row before filtering.
var allCourses = await db.Courses.ToListAsync(cancellationToken);
var matches = allCourses.Where(course => course.LessonCount >= 5).ToList();
~~~

Keep query composition on `IQueryable<T>` until the data needed for the operation has been selected. Be aware that arbitrary C# methods may not translate to SQL. Prefer expressions supported by the database provider.

## Sort and page results

Apply a deterministic order, then page:

~~~csharp
var page = Math.Max(requestedPage, 1);
var pageSize = Math.Clamp(requestedPageSize, 1, 100);

var courses = await db.Courses
    .AsNoTracking()
    .OrderBy(course => course.Title)
    .ThenBy(course => course.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync(cancellationToken);
~~~

Always use a stable order when paging. Without ordering, database row order is not guaranteed. Bound input values to avoid huge requests.

## Project into response models

Use `Select` to retrieve only fields needed by the caller:

~~~csharp
var summaries = await db.Courses
    .AsNoTracking()
    .Where(course => course.IsPublished)
    .OrderBy(course => course.Title)
    .Select(course => new CourseSummary(
        course.Id,
        course.Title,
        course.Lessons.Count))
    .ToListAsync(cancellationToken);
~~~

Projection reduces data transfer and avoids returning persistence entities. A navigation property count can often be translated into a database query expression. Verify generated behavior for complex queries.

Do not call `ToList` prematurely. Once a query is materialized, additional LINQ runs in memory. That may be correct for a small known set, but it can be costly for a large data source.

## Find a single row

Use terminal operators that reflect the expected number of results:

~~~csharp
var course = await db.Courses
    .SingleOrDefaultAsync(item => item.Id == id, cancellationToken);
~~~

- `FirstOrDefaultAsync` returns the first match or a default value, even if there are more matches.
- `SingleOrDefaultAsync` returns zero or one match and throws if there are multiple matches.
- `AnyAsync` checks whether at least one row matches without loading the full collection.
- `CountAsync` counts matching rows at the database.

Use the operator that matches the data rule. For a primary key lookup, duplicate rows should be impossible and `SingleOrDefaultAsync` makes that expectation explicit.

## Query related data

Use `Include` when the query needs related entities:

~~~csharp
var course = await db.Courses
    .AsNoTracking()
    .Include(item => item.Lessons)
    .SingleOrDefaultAsync(item => item.Id == id, cancellationToken);
~~~

For a read API, project the nested values into a DTO:

~~~csharp
var details = await db.Courses
    .Where(item => item.Id == id)
    .Select(item => new CourseDetails(
        item.Id,
        item.Title,
        item.Lessons
            .OrderBy(lesson => lesson.Title)
            .Select(lesson => lesson.Title)
            .ToList()))
    .SingleOrDefaultAsync(cancellationToken);
~~~

Loading multiple collections can multiply rows or result in many queries, depending on the query strategy. Keep the result bounded and inspect query behavior when data volume grows.

## Combine optional filters

Build a query with only the filters supplied by the client:

~~~csharp
IQueryable<Course> query = db.Courses.AsNoTracking();

if (!string.IsNullOrWhiteSpace(search))
{
    var term = search.Trim();
    query = query.Where(course => course.Title.Contains(term));
}

if (publishedOnly)
{
    query = query.Where(course => course.IsPublished);
}

var results = await query
    .OrderBy(course => course.Title)
    .Select(course => new CourseRow(course.Id, course.Title))
    .ToListAsync(cancellationToken);
~~~

Parameter values are passed through the provider rather than concatenated into SQL. Keep user-controlled field names out of dynamic SQL, and allowlist sort properties.

Database string comparison behavior depends on provider and collation. Case sensitivity and text search capabilities may differ between local tests and production. Test with the intended provider.

## Use tracking and no-tracking intentionally

A query returns tracked entities by default. Tracking is useful when you intend to update them through the context. For read-only work, `AsNoTracking` can reduce memory and change-tracking cost.

`AsNoTrackingWithIdentityResolution` can be useful for read-only queries that include repeated references and should return one object instance for each entity key. Understand the extra work it performs before using it.

Do not use a no-tracking entity for an automatic tracked update without attaching it deliberately. A simpler update flow is often to load the existing entity as tracked, assign validated fields, and save.

## Avoid common query performance problems

- **N+1 queries:** iterating through entities and triggering one related query per entity. Use projection or deliberate eager loading.
- **Unbounded result:** add filters and pagination.
- **Too many columns:** project only necessary data.
- **Client-side filtering:** avoid materializing a large table before applying filters.
- **Unstable paging:** use a unique deterministic order.
- **Repeated queries:** cache or combine work only when correctness and freshness allow it.

Measure performance and inspect generated SQL when a query is slow. Add indexes to support observed filters and ordering, but remember that indexes add write and storage costs.

## Exercises with answers

1. **What does deferred execution mean for an EF Core query?**
   Answer: The query is composed first and is generally sent to the database when a terminal operation executes it.

2. **Why should filtering happen before `ToListAsync`?**
   Answer: It lets the database return only matching rows instead of loading all rows for in-memory filtering.

3. **What does `AnyAsync` answer?**
   Answer: Whether at least one matching row exists.

4. **Why project into a DTO?**
   Answer: It returns only needed fields and avoids exposing persistence entities.

5. **Why is `OrderBy` important before `Skip` and `Take`?**
   Answer: It makes page membership deterministic.

6. **When is `AsNoTracking` useful?**
   Answer: For read-only queries where EF Core does not need to track entities.

7. **What is an N+1 query problem?**
   Answer: One query loads a collection and then additional queries are issued for each item's related data.

## Solved coding challenge: search published courses

Filter published courses by an optional title fragment, sort deterministically, page the result, and return a DTO.

~~~csharp
public async Task<IReadOnlyList<CourseRow>> SearchAsync(
    string? term,
    int page,
    int pageSize,
    CancellationToken cancellationToken)
{
    page = Math.Max(page, 1);
    pageSize = Math.Clamp(pageSize, 1, 50);

    IQueryable<Course> query = db.Courses
        .AsNoTracking()
        .Where(course => course.IsPublished);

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

public sealed record CourseRow(int Id, string Title);
~~~

The query remains an `IQueryable<Course>` until `ToListAsync`, so the database can apply the filter, order, page, and projection. Use a safe offset calculation if page values can be extremely large.

**Why this is a solution:** it validates page bounds, uses no-tracking for reads, applies filters before materialization, orders uniquely, and returns only the response fields.

## Chapter recap

- Compose LINQ queries before executing them.
- Filter, sort, page, and project in the database when possible.
- Choose terminal operators that match the expected number of results.
- Use tracking for edits and no-tracking for reads.
- Watch for N+1 queries, large results, and provider-specific behavior.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
