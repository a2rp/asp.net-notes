# Chapter 068 - Add Health Checks and Structured Logging

Health checks report whether an application or its dependencies are ready to serve work. Structured logging records events with named fields so operators can search, filter, and correlate issues. Together, they help teams detect problems without exposing sensitive details to users.

A health endpoint is not a replacement for monitoring. It answers a specific health question at a specific time. Logs describe events and context. Metrics and traces provide other operational signals.

## Add a basic health endpoint

Register health checks and map an endpoint:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHealthChecks();

var app = builder.Build();
app.MapHealthChecks("/health/live");
app.Run();
~~~

A basic endpoint indicates that the app can respond. Add dependency checks only when they are useful for the hosting decision. If a readiness probe depends on a database, a temporary database outage may cause the host to remove every instance at once. Understand the orchestration behavior before adding checks.

## Separate liveness and readiness

Liveness answers whether the process should continue running. It should generally be quick and avoid failing just because an external dependency is temporarily unavailable.

Readiness answers whether the instance should receive new work. It may include dependencies the app needs to serve requests. Tag health checks so each endpoint includes the appropriate set:

~~~csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddCheck<DatabaseHealthCheck>("database", tags: ["ready"]);

var app = builder.Build();
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
});
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});
~~~

A database check can use the application's context:

~~~csharp
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.EntityFrameworkCore;

public sealed class DatabaseHealthCheck(SchoolContext db) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        var canConnect = await db.Database.CanConnectAsync(cancellationToken);
        return canConnect
            ? HealthCheckResult.Healthy("Database is reachable.")
            : HealthCheckResult.Unhealthy("Database is unavailable.");
    }
}
~~~

The check should be bounded and not perform expensive work. Do not return stack traces, connection strings, internal hostnames, or exception messages in a public health response. Restrict detailed health information to authorized operators.

## Choose a safe response format

A load balancer may need only an HTTP status code. An operator dashboard may need more details behind authentication. Configure response writers intentionally. Avoid exposing the full output of dependency checks to the public internet.

Health endpoints can be excluded from authentication if the hosting system needs them, but consider whether that reveals useful information to attackers. Use network restrictions or an internal endpoint where appropriate.

## Write structured logs

Use `ILogger<T>` and message templates with named properties:

~~~csharp
public sealed class CourseService(ILogger<CourseService> logger)
{
    public void LogCourseCreated(int courseId, string title)
    {
        logger.LogInformation(
            "Course {CourseId} created with title {CourseTitle}",
            courseId,
            title);
    }
}
~~~

The placeholders become structured fields. Avoid string interpolation such as `$"Course {id} created"` for log messages when structured data is desired. The logging provider can store fields separately for filtering.

Choose a level based on the event:

- `Trace` and `Debug` for detailed development diagnostics.
- `Information` for significant normal events.
- `Warning` for an unexpected but recoverable condition.
- `Error` when an operation fails.
- `Critical` when the application cannot continue safely.

Do not log passwords, access tokens, connection strings, payment data, or unnecessary personal information. Logs can be widely accessible and retained for a long time.

## Add a logging scope

A scope adds shared context to log entries during an operation:

~~~csharp
using var scope = logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["CustomerId"] = customerId
});

logger.LogInformation("Starting order validation");
logger.LogInformation("Order validation completed");
~~~

Do not add high-cardinality or sensitive values indiscriminately. A request id, operation id, or safe entity identifier can help correlate events. Use tracing systems for cross-service trace context.

## Log exceptions with context

Pass the exception object to the logger so the provider can capture exception details:

~~~csharp
try
{
    await paymentService.ProcessAsync(order, cancellationToken);
}
catch (PaymentUnavailableException exception)
{
    logger.LogWarning(exception, "Payment service unavailable for order {OrderId}", order.Id);
    return Results.Problem(
        title: "Payment is temporarily unavailable",
        statusCode: StatusCodes.Status503ServiceUnavailable);
}
~~~

The response remains safe while the log contains diagnostic details. Catch only exceptions the current layer can handle meaningfully. Avoid logging the same exception at every layer, which creates noisy duplicates.

## Configure providers and levels

ASP.NET Core's logging abstractions allow providers such as console logging, structured log stores, and telemetry platforms. Configure log levels through application configuration so production can reduce noisy messages without code changes. Protect log storage and define retention and access policies.

The same message template can be sent to different providers. Avoid attaching a sensitive object directly to a log event, because serializers may record its properties.

## Exercises with answers

1. **What does a liveness check answer?**
   Answer: Whether the process should continue running and responding at a basic level.

2. **What does readiness answer?**
   Answer: Whether an instance is ready to receive new work, possibly considering required dependencies.

3. **Why might a database check be inappropriate for liveness?**
   Answer: A temporary database outage could cause a host to restart otherwise healthy app processes repeatedly.

4. **What makes a log structured?**
   Answer: Named values in message templates are captured as fields rather than only embedded in a formatted string.

5. **Should a health endpoint return a connection string?**
   Answer: No. It is sensitive and unnecessary for a public health response.

6. **Why pass an exception object to `LogError` or `LogWarning`?**
   Answer: The logging provider can capture exception details and stack information for diagnosis.

7. **Name two values that should not be logged casually.**
   Answer: Passwords and access tokens. Connection strings and payment data are also sensitive.

## Solved coding challenge: add readiness checks and a structured event

Create a health endpoint that returns ready only when a database can connect, plus a service that logs a course creation with a structured id.

~~~csharp
builder.Services.AddHealthChecks()
    .AddCheck<DatabaseHealthCheck>("database", tags: ["ready"]);

var app = builder.Build();
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});
~~~

~~~csharp
public sealed class CourseCreator(ILogger<CourseCreator> logger)
{
    public void Created(int id)
    {
        logger.LogInformation("Course {CourseId} was created", id);
    }
}
~~~

Keep the health response minimal for public access, and add any detailed health output behind an internal or authorized boundary. Ensure the database check has reasonable time limits.

**Why this is a solution:** readiness is based on a tagged dependency check, while operational logs retain a queryable `CourseId` field.

## Chapter recap

- Use separate liveness and readiness checks for different operational decisions.
- Keep probes fast and avoid exposing internal details publicly.
- Use structured log templates with meaningful fields.
- Choose log levels and scopes carefully, and redact sensitive data.
- Protect log storage and health details with access controls.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
