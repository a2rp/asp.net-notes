# Chapter 037 - Apply Rate Limiting to Web APIs

Rate limiting controls how many requests a caller can make during a period or how quickly requests can arrive. It can protect an API from accidental request bursts, reduce unfair resource use, and provide a clear response when a limit is reached.

Rate limiting is not a complete defense against denial-of-service attacks. It does not replace network protection, authentication, input limits, capacity planning, or monitoring. Choose limits based on the endpoint's cost and the expected behavior of legitimate clients.

## Understand common limiter strategies

- **Fixed window:** permits a set number of requests in each fixed time window. It is simple, but callers can make a burst near a window boundary.
- **Sliding window:** spreads permits over a rolling time interval, reducing sharp boundary bursts.
- **Token bucket:** adds tokens over time and lets a client spend them, allowing a controlled burst.
- **Concurrency limiter:** limits the number of simultaneous requests rather than requests per time period.

For example, a fixed window might allow 30 requests per minute. A concurrency limiter might allow only 5 report-generation requests to run at once. Consider whether queued requests are useful. Queues can increase latency and memory use, so many APIs reject immediately.

## Register a named fixed-window policy

ASP.NET Core includes rate-limiting middleware. Register a policy, configure a rejection response, and apply it to endpoints:

~~~csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddFixedWindowLimiter("public-read", limiter =>
    {
        limiter.PermitLimit = 30;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueLimit = 0;
        limiter.AutoReplenishment = true;
    });
});

var app = builder.Build();
app.UseRouting();
app.UseRateLimiter();

app.MapGet("/api/catalog", () => Results.Ok(new[] { "Book", "Notebook" }))
    .RequireRateLimiting("public-read");

app.Run();
~~~

`AddRateLimiter` registers the middleware services. `UseRateLimiter` enables rate limiting in the pipeline. For endpoint-specific policies, register the middleware after routing so endpoint metadata is available. The named policy is attached to the catalog endpoint.

A rejected request receives 429. A response may include retry guidance when the application can calculate it reliably. Do not promise an exact reset time if the limiter configuration or distributed state cannot guarantee it.

## Partition limits by caller

A global limit treats every caller as one group. A partitioned policy gives each caller or group its own limit:

~~~csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("per-caller", context =>
    {
        var partitionKey = context.User.Identity?.Name
            ?? context.Connection.RemoteIpAddress?.ToString()
            ?? "unknown";

        return RateLimitPartition.GetFixedWindowLimiter(
            partitionKey,
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 20,
                Window = TimeSpan.FromMinutes(1),
                QueueLimit = 0,
                AutoReplenishment = true
            });
    });
});

app.MapGet("/api/profile", () => Results.Ok(new { status = "ok" }))
    .RequireRateLimiting("per-caller");
~~~

For authenticated APIs, a stable user or client identity is usually more meaningful than an IP address. For anonymous traffic, IP-based partitioning can be useful but has limitations: several people may share an address, and a caller may change addresses.

Do not use a client-supplied arbitrary header as a trusted identity key unless it is verified. An attacker could change it for every request and create unlimited partitions.

## Configure proxy awareness carefully

When an app runs behind a reverse proxy, `RemoteIpAddress` may identify the proxy rather than the original client. Forwarded headers must be configured to trust only known proxies or networks. Blindly trusting forwarded headers allows a caller to spoof the client address and bypass IP-based partitioning.

Prefer identity-based rate limits for authenticated users. For public anonymous endpoints, configure proxy handling safely and consider a gateway-level limiter as well.

## Choose limits by endpoint cost

A small health check, a database search, and a report export do not have the same cost. Consider separate policies for:

- inexpensive read endpoints,
- sign-in and password-reset attempts,
- expensive search or report generation,
- file uploads,
- public anonymous endpoints.

Use lower burst limits for operations that consume substantial resources or can be abused. Avoid limits so strict that normal users behind a shared network are blocked unfairly. Measure real traffic and adjust based on logs and metrics.

## Understand in-memory and distributed limits

The built-in middleware typically keeps limiter state in the process. If several app instances each allow 30 requests per minute, a caller routed across instances may receive more than 30 total requests. A load balancer may make this unpredictable.

For a multi-instance deployment, consider rate limiting at a shared gateway or use a distributed design when a global per-user limit is required. Do not assume an in-process policy is a global quota. Document where the limit is enforced and what happens during instance restarts.

## Add a concurrency limiter

A concurrency limiter can restrict simultaneous expensive work:

~~~csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddConcurrencyLimiter("reports", limiter =>
    {
        limiter.PermitLimit = 3;
        limiter.QueueLimit = 0;
        limiter.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
    });
});

app.MapPost("/api/reports", async (IReportService reports, CancellationToken cancellationToken) =>
{
    var report = await reports.GenerateAsync(cancellationToken);
    return Results.Ok(report);
}).RequireRateLimiting("reports");
~~~

Use concurrency limits for work that occupies resources while running. The `PermitLimit` is the number of concurrent requests allowed by that policy instance. Cancellation and timeouts still matter for long-running operations.

## Test rate limits

A useful test sends requests until the configured limit is reached and checks the rejection status. Also test that separate partitions behave independently, that a rejected request does not execute the endpoint, and that normal traffic succeeds again after permits replenish.

For production, monitor accepted and rejected counts, latency, and resource use. A rate limit that is never reviewed can either fail to protect the app or block legitimate work.

## Exercises with answers

1. **Which status is commonly used for a rate-limited request?**
   Answer: `429 Too Many Requests`.

2. **What does a concurrency limiter control?**
   Answer: The number of requests running at the same time.

3. **Why use a partitioned policy?**
   Answer: So each caller or group receives an independent limit rather than sharing one global quota.

4. **Why is a caller-provided header a poor trusted partition key?**
   Answer: The caller can change it and create a new partition for every request.

5. **What can go wrong with IP limits behind an unconfigured proxy?**
   Answer: The app may see only the proxy's address, or spoofed forwarded values could bypass the policy.

6. **Does a local in-memory rate limit guarantee a global quota across instances?**
   Answer: No. Each instance may maintain separate limiter state.

7. **Why might queueing rejected work be harmful?**
   Answer: Queues increase latency and use memory, and can keep an overloaded service busy longer.

## Solved coding challenge: protect an expensive endpoint

Allow at most two simultaneous exports and reject additional requests immediately with 429.

~~~csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddConcurrencyLimiter("exports", limiter =>
    {
        limiter.PermitLimit = 2;
        limiter.QueueLimit = 0;
        limiter.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
    });
});

var app = builder.Build();
app.UseRouting();
app.UseRateLimiter();
app.MapPost("/api/exports", async (IExportService exports, CancellationToken cancellationToken) =>
{
    var file = await exports.CreateAsync(cancellationToken);
    return Results.Ok(new { file.Name, file.Size });
}).RequireRateLimiting("exports");
app.Run();
~~~

Register an `IExportService` implementation with dependency injection. Add a test that holds two export calls open, starts a third, and verifies that the third is rejected. In a multi-instance deployment, configure the appropriate shared or gateway-level policy if the limit must apply across all instances.

**Why this is a solution:** the endpoint has a named concurrency policy, no queue, and a 429 rejection code. It limits simultaneous expensive work without pretending that an in-process limiter is a cluster-wide quota.

## Chapter recap

- Rate limiting controls request volume or concurrency.
- Configure policies in services and apply them to endpoints through middleware.
- Partition by a trustworthy identity when callers need independent quotas.
- Account for proxies, multiple instances, and endpoint cost.
- Monitor rejections and tune limits so they protect the service without blocking normal use.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
