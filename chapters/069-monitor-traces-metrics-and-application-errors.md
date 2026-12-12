# Chapter 069 - Monitor Traces, Metrics, and Application Errors

A web app can appear healthy while users are waiting on slow requests or receiving failures. Observability helps you understand what happened inside the app by examining logs, metrics, and traces together.

## Three useful signals

- **Logs** are individual events, such as a validation failure or a payment request timing out.
- **Metrics** are numbers collected over time, such as requests per minute, error count, or memory use.
- **Traces** show the path of one operation across components, such as browser request -> API -> database.

Each answers a different question. Logs explain an event, metrics show a pattern, and traces reveal where time was spent across a request.

## Add useful structured logs

Prefer named fields over building a sentence yourself:

```csharp
app.MapGet("/orders/{id:int}", async (
    int id,
    OrderService orders,
    ILogger<Program> logger) =>
{
    var order = await orders.FindAsync(id);

    if (order is null)
    {
        logger.LogInformation("Order {OrderId} was not found", id);
        return Results.NotFound();
    }

    logger.LogInformation("Loaded order {OrderId}", order.Id);
    return Results.Ok(order);
});
```

The `{OrderId}` token is a structured field. A logging system can filter by its value without parsing a sentence.

## Choose log levels

```csharp
logger.LogTrace("Entering calculation for {OrderId}", orderId);
logger.LogDebug("Using tax category {Category}", category);
logger.LogInformation("Order {OrderId} was accepted", orderId);
logger.LogWarning("Retrying supplier request {Attempt}", attempt);
logger.LogError(exception, "Could not save order {OrderId}", orderId);
```

Use `Information` for meaningful normal events, `Warning` for a recoverable concern, and `Error` when an operation failed. Do not log every request body or every loop iteration in production. Excessive logs add cost and hide important events.

## Measure a custom operation

The framework and hosting environment can expose useful measurements. You can also add a counter for an application-specific event:

```csharp
using System.Diagnostics.Metrics;

var meter = new Meter("CourseStore.Orders");
var acceptedOrders = meter.CreateCounter<long>("orders.accepted");

app.MapPost("/orders", async (CreateOrder input, OrderService service) =>
{
    var order = await service.CreateAsync(input);
    acceptedOrders.Add(1);
    return Results.Created($"/orders/{order.Id}", order);
});
```

A counter only becomes useful when a metrics listener or exporter collects it. Keep metric names and dimensions bounded. A unique user ID or full URL as a metric dimension can create an unmanageably large number of time series.

## Trace a request

Distributed tracing records spans for work performed during one operation. A web request may produce spans for endpoint execution and outgoing HTTP or database calls. Propagate the operation's trace context through supported clients so related spans can be connected.

When adding custom spans, use a stable operation name and record safe attributes such as an order category. Never attach passwords, access tokens, payment details, or full private request payloads.

## Add correlation to logs

A request identifier helps connect related events. ASP.NET Core can include request-scoped information in logs. For application events, use structured fields such as `OrderId`, `CustomerTier`, and `Operation`. Prefer a generated opaque identifier over putting personal data in a correlation value.

```csharp
using (logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["Operation"] = "OrderConfirmation"
}))
{
    logger.LogInformation("Starting confirmation");
    await confirmation.SendAsync(orderId);
    logger.LogInformation("Confirmation finished");
}
```

A scope adds shared fields to log events written while the scope is active.

## Return safe errors to callers

A production response should help a client act without disclosing stack traces, file paths, SQL, or secret configuration. Keep detailed exception data in access-controlled logs and return a stable error response with a trace or support identifier when appropriate.

```csharp
app.UseExceptionHandler();
```

Configure exception handling early in the middleware pipeline. Development diagnostics are useful locally but should not be exposed to public production users.

## Protect observability data

Logs and traces can contain sensitive information. Decide what is allowed, mask or omit secrets, limit retention, restrict access, and audit access where required. Apply the same care to exported telemetry as to a database.

## Exercises with answers

1. **Which signal helps identify a single request's slow database call?**
   **Answer:** A trace with spans for the request and database operation.
2. **Why is a request count a metric instead of a log?**
   **Answer:** It is an aggregate number intended to be analyzed as it changes over time.
3. **What is wrong with using every customer email as a metric label?**
   **Answer:** It exposes personal data and creates too many unique time series.
4. **Where should a stack trace go in production?**
   **Answer:** Into access-controlled diagnostic logs, not the public response.
5. **Improve this log: `logger.LogError($"Order {id} failed")`.**
   **Answer:** `logger.LogError(exception, "Order {OrderId} failed", id);` when an exception exists. This keeps the ID as a structured field.

## Solved coding challenge

**Challenge:** Count successful registrations and log a structured event without logging the submitted password.

```csharp
using System.Diagnostics.Metrics;

var meter = new Meter("CourseStore.Accounts");
var registrations = meter.CreateCounter<long>("accounts.registered");

app.MapPost("/accounts", async (
    RegisterAccount request,
    AccountService accounts,
    ILogger<Program> logger) =>
{
    var account = await accounts.RegisterAsync(request.Email, request.Password);
    registrations.Add(1);
    logger.LogInformation("Account {AccountId} registered", account.Id);
    return Results.Created($"/accounts/{account.Id}", new { account.Id, account.Email });
});

public sealed record RegisterAccount(string Email, string Password);
```

**Solution notes:** The service receives the password to perform registration, but the log and response do not include it. The counter records an aggregate event. Configure a collector before expecting to see the custom metric.

## Chapter recap

- Logs, metrics, and traces answer different diagnostic questions.
- Structured templates make fields searchable.
- Use low-cardinality, non-sensitive metric dimensions.
- Connect events with request or trace identifiers.
- Keep diagnostic details private and public errors minimal.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
