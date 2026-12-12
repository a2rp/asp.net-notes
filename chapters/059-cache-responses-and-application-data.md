# Chapter 059 - Cache Responses and Application Data

Caching keeps a reusable copy of data or a response so the application can avoid repeating expensive work. It can reduce database load and improve response time, but cached information may become stale. Define what may be cached, for how long, and how it is invalidated.

ASP.NET Core has several caching approaches. Output caching stores server responses under configured policies. HTTP response caching follows cache headers and HTTP cache rules. Application data caching stores values such as query results in memory or in a distributed cache.

## Choose the right cache

- **Output cache:** the server controls which endpoint responses are cached and for how long. Useful for public or carefully partitioned responses.
- **Response cache:** honors HTTP cache headers and client or proxy behavior. Useful when browser and intermediary caches should follow HTTP semantics.
- **Application data cache:** stores reusable data independently of a full response. Useful when several endpoints need the same expensive value.
- **Memory cache:** fast process-local storage that disappears on restart and is not shared among instances.
- **Distributed cache:** shared storage that can be used by multiple application instances.

Do not cache every endpoint. Avoid caching personalized, private, or authorization-dependent responses under a key that does not include the user or tenant scope.

## Configure output caching

Register output caching and add its middleware:

~~~csharp
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("PublicCatalog", policy =>
        policy.Expire(TimeSpan.FromSeconds(30))
              .SetVaryByQuery("category", "page"));
});

var app = builder.Build();
app.UseRouting();
app.UseOutputCache();

app.MapGet("/api/catalog", (string? category, int? page) =>
    Results.Ok(new { category, page, items = Array.Empty<string>() }))
    .CacheOutput("PublicCatalog");
~~~

The policy varies by the query parameters that affect the response. If a relevant value is omitted from the cache key, one request may receive another request's cached result. The example is intended for public data; add correct authorization and vary behavior for protected responses.

Output caching is configured by the server rather than relying only on client cache headers. It can be applied to endpoints or configured through policies. Test cache behavior, especially the key, expiration, and invalidation behavior.

## Use HTTP response caching

Response caching middleware follows HTTP cache headers and cacheability rules:

~~~csharp
builder.Services.AddResponseCaching();
var app = builder.Build();
app.UseResponseCaching();
app.MapGet("/api/public-version", (HttpResponse response) =>
{
    response.Headers.CacheControl = "public,max-age=60";
    return Results.Ok(new { version = "1" });
});
~~~

This is useful when HTTP clients and intermediary caches should participate. A browser or proxy can send request headers that affect whether the response is reused. Do not assume response caching guarantees a cache hit.

Never mark private user data as public. Review `Cache-Control` headers on sensitive responses and configure `no-store` when the response must not be stored by caches.

## Cache application data

`IMemoryCache` stores values in the current process:

~~~csharp
public sealed class CourseSummaryCache(IMemoryCache cache, SchoolContext db)
{
    public async Task<CourseSummary?> GetAsync(
        int id,
        CancellationToken cancellationToken)
    {
        return await cache.GetOrCreateAsync($"course:{id}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(2);
            return await db.Courses
                .AsNoTracking()
                .Where(course => course.Id == id)
                .Select(course => new CourseSummary(course.Id, course.Title))
                .SingleOrDefaultAsync(cancellationToken);
        });
    }
}
~~~

Register memory cache with `builder.Services.AddMemoryCache()`. Set an expiration and consider memory limits. A memory cache is per process, so multiple app instances can hold different values.

A distributed cache can share values among instances. Use `IDistributedCache` when shared cache behavior is required, but remember that it stores bytes and typically requires serialization. Distributed caches introduce network latency and availability considerations.

## Invalidate or refresh cached data

When source data changes, choose an invalidation approach:

- Remove or update a specific cache key after a successful database write.
- Use a short expiration when small amounts of staleness are acceptable.
- Use a versioned key so a new version naturally becomes a separate entry.
- Use output cache tag invalidation where configured and supported.

Cache invalidation is part of correctness. If a user updates a course and continues seeing the old title, either refresh the data or use an expiration appropriate to the product's expectations.

For `IMemoryCache`, remove a key after a successful save:

~~~csharp
await db.SaveChangesAsync(cancellationToken);
cache.Remove($"course:{course.Id}");
~~~

When multiple app instances use an in-process cache, removing a key on one instance does not remove it from the others. Use shared invalidation or a distributed cache if cross-instance freshness is required.

## Design cache keys and privacy boundaries

A key must include all values that affect the cached result: locale, tenant, user identity, query filters, permission scope, and data version as applicable. For example, `course-list:{tenant}:{locale}:v2` is safer than a generic `course-list` if results differ by tenant or locale.

Do not place passwords, access tokens, or unnecessary personal data in cache keys. Keys may appear in diagnostics. Protect the cache network and restrict access to its contents.

## Avoid common cache problems

- **Stale data:** choose expiry and invalidation intentionally.
- **Cache stampede:** many requests miss at once and repeat the expensive query. Use a coordinated factory or locking strategy where appropriate.
- **Unbounded memory growth:** use expiration and size limits for memory cache.
- **Wrong response reused:** vary by every input that changes the output.
- **Sensitive data exposed:** avoid public caching for private or authorization-dependent responses.
- **Assuming memory is shared:** use distributed storage or a shared output cache when instances must agree.

Caching is an optimization, not a source of truth. The application should remain correct when an entry is missing or evicted.

## Exercises with answers

1. **What is the main difference between output caching and response caching?**
   Answer: Output caching is configured by the server; response caching follows HTTP cache headers and client or intermediary rules.

2. **What is the scope of `IMemoryCache`?**
   Answer: The current application process.

3. **What must a cache key include?**
   Answer: Every relevant input or scope that changes the cached result, such as tenant, user, locale, and query filters.

4. **Why should private user responses not be cached as public?**
   Answer: Another user or shared intermediary could receive data they are not authorized to see.

5. **What is cache invalidation?**
   Answer: Removing or refreshing cached values when their source data changes or becomes too old.

6. **What is a cache stampede?**
   Answer: Many simultaneous cache misses causing repeated expensive work against the source.

7. **Should the system fail if a nonessential cache entry is missing?**
   Answer: Usually no. The app should be able to rebuild it from the source of truth.

## Solved coding challenge: cache a public category list

Cache a public category list for 60 seconds and ensure it varies by locale. This example uses output caching:

~~~csharp
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("CategoryList", policy =>
        policy.Expire(TimeSpan.FromSeconds(60))
              .SetVaryByQuery("locale"));
});

var app = builder.Build();
app.UseRouting();
app.UseOutputCache();

app.MapGet("/api/categories", (string? locale) =>
{
    var language = string.IsNullOrWhiteSpace(locale) ? "en" : locale;
    var categories = language == "fr"
        ? new[] { "Livres", "Papeterie" }
        : new[] { "Books", "Stationery" };
    return Results.Ok(new { locale = language, categories });
}).CacheOutput("CategoryList");

app.Run();
~~~

The policy includes `locale` in the cache variation so one locale does not receive another locale's response. In production, restrict locale values to a supported allowlist and use a data service for the category list.

**Why this is a solution:** it gives a short server-controlled expiration and includes the query input that changes the response in the cache key.

## Chapter recap

- Cache responses or application data according to the use case.
- Output caching is server-configured; response caching follows HTTP cache semantics.
- Memory cache is process-local; distributed caches share data across instances.
- Include every response-affecting input in the cache key and protect user boundaries.
- Use expiration and invalidation, and keep the durable source of truth outside the cache.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
