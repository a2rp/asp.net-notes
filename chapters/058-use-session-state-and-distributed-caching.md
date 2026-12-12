# Chapter 058 - Use Session State and Distributed Caching

HTTP is stateless: each request is independent unless the application connects it to stored state. ASP.NET Core session gives a browser a temporary server-side state bucket, while distributed caching stores values that can be shared across app instances through a cache implementation.

Session is convenient for small, temporary user-specific data. It should not become the application's database or the source of truth for important transactions. A cache is also temporary and may evict data.

## Configure session state

Session uses an `IDistributedCache` implementation as its backing store. For local learning, an in-memory implementation can be configured:

~~~csharp
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
});

var app = builder.Build();
app.UseRouting();
app.UseSession();
app.MapControllers();
~~~

`AddDistributedMemoryCache` implements the distributed cache interface but stores values in the current process. It is not shared between application instances and is lost when the process restarts. Use an appropriate shared cache implementation for a multi-instance production app.

Add session middleware after routing and before endpoint execution. Session state is available through `HttpContext.Session` after `UseSession` has run.

The session cookie contains a session identifier, not the whole session data. Protect cookies with HTTPS and appropriate flags. Do not put secret or authoritative information in the session merely because it is server-side.

## Read and write small values

Session provides methods for basic values. Extension methods from `Microsoft.AspNetCore.Http` make strings convenient:

~~~csharp
using Microsoft.AspNetCore.Http;

app.MapPost("/basket/add/{id:int}", (int id, HttpContext context) =>
{
    var count = context.Session.GetInt32("basket-count") ?? 0;
    context.Session.SetInt32("basket-count", count + 1);
    return Results.Ok(new { count = count + 1 });
});

app.MapGet("/basket", (HttpContext context) =>
{
    var count = context.Session.GetInt32("basket-count") ?? 0;
    return Results.Ok(new { count });
});
~~~

Session stores byte arrays. String and integer helpers serialize simple values. For structured data, serialize a small DTO intentionally, but do not use session as a general object database. Keep values small and avoid placing large collections in every user's session.

For asynchronous backing stores, call `LoadAsync` before accessing session when the provider supports async loading. This can avoid a synchronous load on the request path:

~~~csharp
await context.Session.LoadAsync(cancellationToken);
var count = context.Session.GetInt32("basket-count") ?? 0;
~~~

## Understand session limitations

Session data is considered ephemeral. The application should work if it disappears. Do not store an order that has not been persisted, a payment result, or a durable workflow only in session. Store important data in a database and use session only for convenience.

Session is non-locking and coherent: concurrent requests that modify session may overwrite each other's changes. For example, two browser requests can read the same count, increment it, and save the same new value. Do not use session as a concurrency-safe counter or shared coordination mechanism.

The app should also handle a missing or expired session gracefully. A session identifier is not proof that a user may access a resource. Use authentication and authorization separately.

## Use a distributed cache directly

`IDistributedCache` stores byte values by key with expiration. An application can use it to share short-lived data across app instances when backed by a shared implementation:

~~~csharp
using System.Text;
using Microsoft.Extensions.Caching.Distributed;

public sealed class WelcomeCache(IDistributedCache cache)
{
    public async Task<string?> GetAsync(CancellationToken cancellationToken)
    {
        var bytes = await cache.GetAsync("welcome-message", cancellationToken);
        return bytes is null ? null : Encoding.UTF8.GetString(bytes);
    }

    public Task SetAsync(string value, CancellationToken cancellationToken)
    {
        var bytes = Encoding.UTF8.GetBytes(value);
        return cache.SetAsync(
            "welcome-message",
            bytes,
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
            },
            cancellationToken);
    }
}
~~~

Register a distributed cache implementation in dependency injection. A memory cache is suitable for a single process or development. Production systems may use a shared cache server or managed service. Select based on availability, security, latency, and operational needs.

## Set expiration deliberately

Cache entries need an expiration or explicit invalidation strategy. An absolute expiration removes the item after a fixed period. A sliding expiration extends the lifetime while the item is accessed, which can keep popular data indefinitely unless paired with an absolute limit.

Choose freshness based on the data. Frequently changing permissions or account status should not remain stale for long. Do not cache personalized responses under a key that omits user identity or tenant boundaries.

Cache keys should be deterministic and include the relevant scope:

~~~csharp
var key = $"course-summary:{tenantId}:{courseId}:v1";
~~~

Do not put private user data into a shared cache under a key that other users can guess. Restrict access to the cache and protect sensitive values appropriately.

## Understand cache failures

A cache can be unavailable, slow, or evict entries. Decide whether the application can fall back to the source database or should fail. Avoid a retry storm when the cache is down. Monitor hit rate, misses, latency, memory, and errors.

A cache is not automatically a performance win. Measure before adding it. Keep the source of truth in durable storage and design cache invalidation for writes.

## Exercises with answers

1. **What does session use as its storage abstraction?**
   Answer: An `IDistributedCache` implementation.

2. **Is `AddDistributedMemoryCache` shared across multiple app servers?**
   Answer: No. It is process-local memory even though it implements the distributed cache interface.

3. **Should a payment result exist only in session?**
   Answer: No. Persist important transaction data in a durable store.

4. **Why can concurrent session updates lose a count increment?**
   Answer: Session is non-locking, so requests can read the same value and overwrite each other's changes.

5. **What should every cache entry have or be governed by?**
   Answer: An expiration and/or deliberate invalidation strategy.

6. **Why include tenant or user scope in a cache key?**
   Answer: To prevent one tenant or user from receiving another's cached data.

7. **Does a session id replace authentication?**
   Answer: No. Session state does not establish the caller's identity or permissions.

## Solved coding challenge: store a temporary wizard choice

Configure session for a small temporary wizard and add endpoints that store and read a selected topic. The value is convenience state only; a final submission must still be validated and saved durably.

~~~csharp
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(15);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
});

var app = builder.Build();
app.UseRouting();
app.UseSession();

app.MapPost("/wizard/topic/{topic}", (string topic, HttpContext context) =>
{
    if (string.IsNullOrWhiteSpace(topic) || topic.Length > 40)
    {
        return Results.BadRequest();
    }

    context.Session.SetString("wizard-topic", topic.Trim());
    return Results.NoContent();
});

app.MapGet("/wizard/topic", (HttpContext context) =>
{
    var topic = context.Session.GetString("wizard-topic");
    return topic is null
        ? Results.NotFound()
        : Results.Ok(new { topic });
});

app.Run();
~~~

For production across multiple instances, replace process-local cache registration with a shared `IDistributedCache` implementation. Add authentication if the wizard is private, and persist the final data in a durable store.

**Why this is a solution:** the example uses session for one small temporary value, validates its length, handles an absent value, and does not treat session as durable storage.

## Chapter recap

- Session is temporary per-browser state backed by a cache implementation.
- In-memory cache is process-local and not shared across app instances.
- Keep session small and non-authoritative; concurrent updates may overwrite each other.
- Use expiration, scoped keys, and explicit invalidation for distributed cache entries.
- Keep durable business data in a database and handle cache failures deliberately.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
