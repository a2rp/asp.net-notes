# Chapter 070 - Improve Application Performance

Performance is how quickly and reliably an application responds while using resources responsibly. A page that loads quickly for one developer may slow down when many people use it, so measure real behavior before changing code.

## Start with a measurement

Record the symptom before optimizing:

- Which route is slow?
- Is the delay in application code, database work, network transfer, or the browser?
- Does it happen for one request or only under concurrent load?
- What changed when the slowdown began?

Use a repeatable test with realistic data. Compare the same measurements before and after a change. Avoid guessing based on a single local request.

## Keep request paths asynchronous

When an operation waits for I/O, use its asynchronous API so a request thread is not blocked while waiting.

```csharp
app.MapGet("/courses", async (SchoolContext db, CancellationToken cancellationToken) =>
{
    return await db.Courses
        .AsNoTracking()
        .OrderBy(course => course.Title)
        .Select(course => new CourseListItem(course.Id, course.Title))
        .ToListAsync(cancellationToken);
});

public sealed record CourseListItem(int Id, string Title);
```

Avoid `.Result`, `.Wait()`, or synchronous database calls in an asynchronous request path. Async does not make CPU-heavy work faster, but it helps the server use threads efficiently while I/O is pending.

## Return only the data needed

Loading full entities when a screen needs two fields uses extra memory and transfers unnecessary data. Projection selects only needed values. `AsNoTracking` is useful for read-only queries because EF Core does not need to track changes for those results.

For large lists, paginate rather than returning every row:

```csharp
var page = Math.Max(1, requestedPage);
var pageSize = Math.Clamp(requestedPageSize, 1, 100);

var courses = await db.Courses
    .AsNoTracking()
    .OrderBy(course => course.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .Select(course => new CourseListItem(course.Id, course.Title))
    .ToListAsync(cancellationToken);
```

For very large or frequently changing data, keyset pagination may be more stable and efficient than skipping many rows. Index columns used in filters and ordering, then inspect the actual query plan.

## Cache with a clear rule

Cache data that is expensive to compute or fetch and safe to reuse. Define what invalidates it and how stale it may be. Shared caches are useful across multiple app instances. Do not place personalized or permission-sensitive responses in a shared cache without a correct cache key and security review.

```csharp
builder.Services.AddMemoryCache();

public sealed class CourseCatalog(IMemoryCache cache, SchoolContext db)
{
    public Task<List<CourseListItem>> GetAsync(CancellationToken token) =>
        cache.GetOrCreateAsync("course-catalog-v1", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(2);
            return await db.Courses.AsNoTracking()
                .OrderBy(course => course.Title)
                .Select(course => new CourseListItem(course.Id, course.Title))
                .ToListAsync(token);
        })!;
}
```

This simple example caches a public catalog briefly. In a multi-server deployment, each process has its own memory cache, so entries may differ between servers.

## Reduce response work and size

Useful techniques include:

- Serve optimized static assets and set appropriate cache headers.
- Compress text responses when the hosting setup supports it.
- Avoid repeatedly serializing or calculating the same expensive result.
- Use streaming for genuinely large responses when the client can consume data incrementally.
- Avoid making many sequential network calls when independent calls can safely run concurrently.

Compression saves bandwidth but uses CPU. Images and other already-compressed formats often gain little from further compression.

## Control outgoing HTTP connections

Create outgoing clients through `IHttpClientFactory` instead of constructing a new low-level client for every request. Configure timeouts and resilience behavior for the dependency, and pass cancellation tokens through.

```csharp
builder.Services.AddHttpClient<WeatherClient>(client =>
{
    client.BaseAddress = new UriBuilder(Uri.UriSchemeHttps, "weather.internal").Uri;
    client.Timeout = TimeSpan.FromSeconds(5);
});
```

A timeout bounds how long a request waits. It does not mean the remote service has undone work that already started.

## Avoid premature complexity

Do not add caching, pooling, custom batching, or parallelism until measurements show a bottleneck. Each optimization creates behavior to maintain. A cache with incorrect invalidation can show stale or unauthorized data, and unbounded parallel calls can overload a dependency.

## Exercises with answers

1. **A page loads 50,000 rows but shows 20. What should change?**
   **Answer:** Add server-side pagination and project only the columns the page uses.
2. **A database query waits for I/O. Should the endpoint block with `.Result`?**
   **Answer:** No. Use the asynchronous query method and await it.
3. **Why is `AsNoTracking` appropriate for a read-only list?**
   **Answer:** The returned entities do not need change tracking, reducing overhead.
4. **When can shared caching expose private data?**
   **Answer:** When a personalized response is cached under a key that does not distinguish users or permissions.
5. **What evidence should justify a performance change?**
   **Answer:** A repeatable measurement that identifies a bottleneck and a before/after comparison.

## Solved coding challenge

**Challenge:** Implement a safe paginated endpoint that returns no more than 50 courses and does not track read-only results.

```csharp
app.MapGet("/courses", async (
    int? page,
    int? size,
    SchoolContext db,
    CancellationToken token) =>
{
    var currentPage = Math.Max(page ?? 1, 1);
    var pageSize = Math.Clamp(size ?? 20, 1, 50);

    var items = await db.Courses
        .AsNoTracking()
        .OrderBy(course => course.Id)
        .Skip((currentPage - 1) * pageSize)
        .Take(pageSize)
        .Select(course => new CourseListItem(course.Id, course.Title))
        .ToListAsync(token);

    return Results.Ok(new { currentPage, pageSize, items });
});
```

**Why this is a solution:** Defaults make the endpoint usable without query parameters. The page size is clamped, the ordering is deterministic, results are projected, and cancellation flows into the database operation.

## Chapter recap

- Measure the actual bottleneck before optimizing.
- Use asynchronous I/O and pass cancellation tokens.
- Project, paginate, and avoid tracking read-only query results.
- Cache only with clear freshness and security rules.
- Re-measure after each change and retain the simpler design when results are equal.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
