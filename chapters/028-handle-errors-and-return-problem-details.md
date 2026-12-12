# Chapter 028 - Handle Errors and Return Problem Details

A web application should return useful, consistent error responses without exposing private implementation details. A client needs to know whether input was invalid, a resource was missing, or the server failed. It does not need a stack trace, database connection string, or secret.

ASP.NET Core provides exception-handling middleware and support for the Problem Details response format. Problem Details is a standard JSON shape for communicating an HTTP error with a status and human-readable explanation.

## Distinguish expected errors from unexpected failures

Expected outcomes should be handled deliberately:

- Invalid input can produce `400 Bad Request` with validation details.
- A missing resource can produce `404 Not Found`.
- A state conflict can produce `409 Conflict`.
- An unauthenticated request can produce `401 Unauthorized`.
- A forbidden action can produce `403 Forbidden`.

Unexpected exceptions indicate that the application could not complete a request. Log diagnostic information on the server, return a generic `500 Internal Server Error` response, and avoid sending exception details to the client.

## Add exception-handling middleware

Register Problem Details services and exception handling middleware in `Program.cs`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();
app.MapGet("/fail", () => throw new InvalidOperationException("Internal diagnostic detail"));
app.Run();
~~~

In supported ASP.NET Core versions, `AddProblemDetails` provides an error response writer used by the exception-handling middleware. The client receives a generic error response rather than the exception message. The exception is still available to server-side logging and diagnostics.

Place error-handling middleware early enough to catch failures from later middleware and endpoints. An exception thrown before the handler runs cannot be handled by it. Configure environment-specific developer diagnostics carefully. Detailed exception pages are for local development, not public production responses.

`UseStatusCodePages` can provide a response body for certain status codes that otherwise have no body. It does not convert every error into an exception and should be configured so it does not overwrite a useful endpoint response.

## Return a deliberate Problem Details response

An endpoint can return a problem response for a known failure:

~~~csharp
app.MapGet("/api/books/{id:int}", (int id) =>
{
    if (id < 1)
    {
        return Results.Problem(
            title: "Invalid book id",
            detail: "The id must be a positive number.",
            statusCode: StatusCodes.Status400BadRequest);
    }

    return Results.NotFound();
});
~~~

Use a stable, non-sensitive `title` and `detail`. Do not include SQL text, filesystem paths, credentials, or internal exception messages. A client can make decisions from the status and a safe problem type or error code.

For MVC controllers, `Problem(...)` or `ValidationProblem(...)` can create similar responses:

~~~csharp
[ApiController]
[Route("api/books")]
public sealed class BooksController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get(int id)
    {
        if (id < 1)
        {
            return Problem(
                title: "Invalid book id",
                detail: "The id must be positive.",
                statusCode: StatusCodes.Status400BadRequest);
        }

        return NotFound();
    }
}
~~~

A `[ApiController]` automatically creates a validation response when model state is invalid. Keep the format consistent across endpoints. If an API has custom error codes, add them as safe extension properties and document their meaning within the API contract.

## Handle validation errors clearly

A validation response should identify which input fields need attention:

~~~csharp
var errors = new Dictionary<string, string[]>
{
    ["title"] = ["Title is required."],
    ["pageCount"] = ["Page count must be greater than zero."]
};

return Results.ValidationProblem(errors);
~~~

The client can display field-specific messages. Use clear language and avoid messages that reveal sensitive account state. For example, an authentication flow may use a generic message to avoid revealing whether a particular account exists.

## Log details safely

Log exceptions with structured logging on the server:

~~~csharp
try
{
    await orderService.SubmitAsync(order, cancellationToken);
}
catch (PaymentProviderException exception)
{
    logger.LogError(exception, "Payment submission failed for order {OrderId}", order.Id);
    return Results.Problem(
        title: "Payment could not be completed",
        statusCode: StatusCodes.Status502BadGateway);
}
~~~

Only catch an exception when the application can take a useful action, such as retrying safely, translating a known failure, or returning a safe response. Avoid empty `catch` blocks. Do not log passwords, access tokens, payment card numbers, or other sensitive values.

For an unexpected exception, let configured error middleware handle it unless local recovery is appropriate. Logging the same exception at several layers can create duplicate events. Decide which layer owns the log.

## Correlate errors with requests

A request or trace identifier helps connect a response to server-side logs. ASP.NET Core exposes trace information through the request context and diagnostics. Include a safe correlation identifier in logs and, when useful, in error responses. Do not expose internal stack frames or machine-specific paths.

~~~csharp
app.MapGet("/api/diagnostic", (HttpContext context) =>
    Results.Problem(
        title: "Request could not be completed",
        extensions: new Dictionary<string, object?>
        {
            ["traceId"] = context.TraceIdentifier
        },
        statusCode: StatusCodes.Status500InternalServerError));
~~~

This code demonstrates an extension property. In normal operation, do not make an endpoint that deliberately returns 500. The framework's configured error handler can supply safe trace information consistently.

## Common error-handling mistakes

- **Showing a detailed exception page in production:** it can reveal application internals.
- **Returning 200 for a failed operation:** clients cannot interpret the result correctly.
- **Exposing exception messages in JSON:** messages may contain private data or implementation details.
- **Catching every exception and continuing:** the application may return misleading or corrupted results.
- **Replacing a useful validation response with a generic page:** preserve field-level guidance where safe.
- **Logging secrets while debugging:** logs require the same care as other sensitive data stores.

## Exercises with answers

1. **Should a production response include a stack trace?**
   Answer: No. Log diagnostic details securely on the server and return a generic safe response.

2. **What does Problem Details provide?**
   Answer: A consistent structure for describing an HTTP error, including its status and safe explanatory details.

3. **Which middleware can handle unexpected endpoint exceptions?**
   Answer: Exception-handling middleware, configured to run before the endpoints it should protect.

4. **What status is appropriate for a missing resource?**
   Answer: `404 Not Found`.

5. **When should code catch a specific exception?**
   Answer: When it can take a meaningful action, such as safe recovery or translating the failure into an appropriate response.

6. **Name two kinds of data that should not be logged casually.**
   Answer: Passwords and access tokens. Other examples include payment details and sensitive personal data.

7. **Does `UseStatusCodePages` replace exception handling?**
   Answer: No. It can add bodies to certain status responses, while exception middleware handles unhandled exceptions.

## Solved coding challenge: consistent missing-book errors

Create a Minimal API endpoint that returns a book for id 5, a Problem Details 400 response for a non-positive id, and a 404 response for other positive ids.

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/api/books/{id:int}", (int id) =>
{
    if (id <= 0)
    {
        return Results.Problem(
            title: "Invalid book id",
            detail: "Provide a positive integer id.",
            statusCode: StatusCodes.Status400BadRequest);
    }

    if (id != 5)
    {
        return Results.Problem(
            title: "Book not found",
            statusCode: StatusCodes.Status404NotFound);
    }

    return Results.Ok(new { id = 5, title = "Learning ASP.NET Core" });
});

app.Run();
~~~

**Why this is a solution:** each branch returns the status that matches the outcome, and each error body avoids exposing private server details. In a production application, the sample record lookup would be delegated to a service.

## Chapter recap

- Return correct statuses for expected failures and handle unexpected failures centrally.
- Problem Details gives APIs a consistent error shape.
- Keep public error messages safe and useful, and log details on the server.
- Place exception middleware before the components it needs to protect.
- Avoid logging secrets and avoid exposing stack traces in production.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
