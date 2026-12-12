# Chapter 014 - Add Logging and Diagnostics

## What is application logging?

Logging records events that help developers understand what an application is doing. A useful log helps answer questions such as:

- Did the application start?
- Which operation failed?
- Was the failure expected or unexpected?
- Which request or record was involved?

ASP.NET Core provides logging abstractions through `ILogger<T>`. The application writes through the abstraction, and configured providers decide where entries go, such as the console or a centralized logging system.

## Use a typed logger

A minimal endpoint can receive a logger through dependency injection:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/products/{id:int}",
    (int id, ILogger<Program> logger) =>
    {
        logger.LogInformation("Product lookup requested for {ProductId}", id);
        return Results.Ok(new { Id = id, Name = "Example product" });
    });

app.Run();
~~~

The placeholder `{ProductId}` creates structured data. A logging system can filter or search that field separately from the message text.

## Prefer structured logging

Use a message template with named values:

~~~csharp
logger.LogInformation(
    "Order {OrderId} was created for customer {CustomerId}",
    orderId,
    customerId);
~~~

Avoid building the message through interpolation:

~~~csharp
logger.LogInformation($"Order {orderId} was created");
~~~

The template form lets providers preserve the values as fields and can avoid formatting the message when a level is disabled. Do not log passwords, tokens, payment details, or unnecessary personal information.

## Choose a log level

Common levels from least severe to most severe are:

- **Trace:** Very detailed diagnostic information.
- **Debug:** Information useful while debugging.
- **Information:** Normal application events, such as a successful operation.
- **Warning:** Unexpected or unusual behavior that did not prevent the operation from continuing.
- **Error:** A failure that prevented a particular operation from completing.
- **Critical:** A severe failure that may require immediate attention.

Example:

~~~csharp
logger.LogWarning("Inventory for {Sku} is below its reorder level", sku);
logger.LogError(exception, "Could not save order {OrderId}", orderId);
~~~

Do not log every normal request at Error level. Incorrect levels make alerts noisy and hide important failures.

## Configure log levels

An appsettings file can set category-specific thresholds:

~~~json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
~~~

The default threshold controls application categories unless a more specific category overrides it. A higher threshold filters out less severe events. Production environments may use a different threshold from local development.

## Include an exception correctly

When an exception occurs, pass the exception object to the logger:

~~~csharp
try
{
    await orderService.SaveAsync(order);
}
catch (Exception exception)
{
    logger.LogError(exception, "Could not save order {OrderId}", order.Id);
    throw;
}
~~~

The logger can record the stack trace and exception details. Rethrowing preserves the failure for the higher-level error handler. Do not expose exception messages or stack traces to an untrusted client.

Catch a specific exception when the application can handle that specific situation. Catching every exception and pretending the operation succeeded makes errors difficult to diagnose.

## Group related messages with a scope

A logging scope attaches shared values to messages emitted during a block of work:

~~~csharp
using (logger.BeginScope(new Dictionary<string, object>
{
    ["OrderId"] = orderId,
    ["Operation"] = "Checkout"
}))
{
    logger.LogInformation("Validating order");
    logger.LogInformation("Saving order");
}
~~~

The scope is disposed when the block ends. Do not place secrets or sensitive values in scope properties, because every log within the scope may include them.

## Logs and diagnostics are different

Logs are human-readable or searchable events. Diagnostics is a broader term that can include logs, metrics, traces, health checks, and runtime data. A log can say that a database call failed. A metric can show how often failures happen. A trace can show how a request moved through multiple services.

Later chapters cover health checks and observability. Start with clear logs that include useful context and omit secrets.

## Common logging problems

- **No logs appear:** Check the configured provider and log-level threshold.
- **Too much output:** Raise thresholds for noisy framework categories or reduce repeated messages.
- **One event is hard to search:** Use structured placeholders instead of embedding values into a formatted string.
- **Logs contain sensitive data:** Stop logging the value, restrict access, and handle any exposed credential appropriately.
- **Exceptions are missing stack traces:** Pass the exception object as the first argument to the error logging method.

## Exercises with answers

### 1. What does `ILogger<T>` provide?

**Answer:** A typed logging abstraction whose category is associated with the type, allowing the app to write structured events through configured providers.

### 2. Why use `{OrderId}` in a log template?

**Answer:** It preserves the order ID as structured data that a log provider can filter or search.

### 3. Which log level fits an operation that failed and could not complete?

**Answer:** Error is usually appropriate. A severe application-wide failure may be Critical.

### 4. Should a client receive an exception stack trace in production?

**Answer:** No. It can reveal implementation details. Log diagnostic details on the server and return a safe error response.

### 5. What is the purpose of a logging scope?

**Answer:** It attaches shared context to multiple log messages emitted during a bounded operation.

### 6. Why avoid logging an access token?

**Answer:** Logs may be retained, copied, and viewed by more people or systems than the secret store. An exposed token can grant access to an account or service.

### 7. What should you check when an Information message is missing?

**Answer:** Check the provider, the active logging configuration, and the minimum level for the category.

## Coding challenge: Log an input operation safely

Create a GET route `/double/{value:int}` that logs the requested integer at Information level and returns its doubled value. Use checked arithmetic and return a 400 response if the result overflows. Do not log any secret.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/double/{value:int}",
    (int value, ILogger<Program> logger) =>
    {
        logger.LogInformation("Double operation requested for {Value}", value);
        try
        {
            int result = checked(value * 2);
            return Results.Ok(new { Input = value, Result = result });
        }
        catch (OverflowException exception)
        {
            logger.LogWarning(exception,
                "Double operation overflowed for {Value}", value);
            return Results.BadRequest(new { Error = "Value is too large." });
        }
    });

app.Run();
~~~

The normal input is logged as structured data. An overflow is a client-input boundary case, so the endpoint logs a warning and returns a safe response rather than a stack trace.

## Chapter recap

- Use `ILogger<T>` for application logging.
- Prefer structured message templates with named fields.
- Choose levels according to severity and operational use.
- Pass exception objects to logs, but keep diagnostics out of public responses.
- Never log secrets or unnecessary personal data.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
