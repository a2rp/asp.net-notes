# Chapter 004 - Learn Web and HTTP Foundations

## What is HTTP?

HTTP is a request and response protocol used by web browsers and services. A client sends a request to a server. The server processes it and sends a response. The client could be a browser, phone app, command-line tool, or another server.

A request has a method, a path, headers, and sometimes a body. A response has a status code, headers, and sometimes a body.

~~~text
Request:
  Method: GET
  Path: /products/42
  Header: Accept: application/json
  Body: none

Response:
  Status: 200 OK
  Header: Content-Type: application/json
  Body: { "id": 42, "name": "Blue mug" }
~~~

The path is the part of the address that selects a resource or action in your app. The method describes what kind of operation the client wants to perform.

## Common HTTP methods

| Method | Common purpose | Example |
| --- | --- | --- |
| GET | Read data without changing it | Read product 42 |
| POST | Create a resource or submit an operation | Add a new product |
| PUT | Replace a resource representation | Replace product 42 fields |
| PATCH | Change selected fields | Change product 42 price |
| DELETE | Remove a resource | Delete product 42 |

Method names describe intended behavior, but the endpoint implementation must actually follow that behavior. A GET endpoint should not unexpectedly delete records. Browsers, proxies, and clients may retry or cache requests based on method expectations.

## Safe and idempotent operations

A method is called **safe** when the client is asking to read and should not cause a requested state change. GET is intended to be safe. A method is **idempotent** when repeating the same request has the same intended effect as making it once. GET, PUT, and DELETE are generally designed to be idempotent. POST is not automatically idempotent.

For example, sending `PUT /api/products/42` twice with the same product representation should leave the product in the same final state as sending it once. Sending a payment or order creation POST twice might create two orders unless the application prevents duplicates.

## Headers and content types

Headers carry metadata about a request or response. Examples include:

- `Accept` tells the server which response formats the client can process.
- `Content-Type` identifies the format of a request or response body.
- `Authorization` carries authentication credentials. Treat its value as sensitive.
- `Cache-Control` gives caching instructions.

A JSON request commonly has `Content-Type: application/json`. A response containing JSON commonly has the same content type. The body itself is text encoded as JSON, for example:

~~~json
{
  "title": "Practice HTTP",
  "isDone": false
}
~~~

Do not assume every request has a body. A normal GET request usually has no body. For a form upload, the body format may be multipart form data instead of JSON.

## Status codes

The status code tells the client the broad result of the request:

- **200 OK:** The request succeeded and a response body may be included.
- **201 Created:** A new resource was created. The response can identify its location.
- **204 No Content:** The request succeeded and there is no response body.
- **400 Bad Request:** The submitted input is invalid or cannot be processed.
- **401 Unauthorized:** The request lacks valid authentication.
- **403 Forbidden:** The identity is known but is not allowed to perform the operation.
- **404 Not Found:** No matching resource or endpoint was found.
- **409 Conflict:** The requested change conflicts with the current state.
- **500 Internal Server Error:** The server encountered an unexpected failure.

A 401 response is about authentication. A 403 response is about permission. A 404 for a product is different from a 500 caused by an application bug.

## A route can use method and path together

In ASP.NET Core Minimal APIs, map a method to a path:

~~~csharp
var app = WebApplication.Create();

app.MapGet("/api/products", () => new[]
{
    new { Id = 1, Name = "Blue mug" },
    new { Id = 2, Name = "A5 notebook" }
});

app.MapGet("/api/products/{id:int}", (int id) =>
    Results.Ok(new { Id = id, Name = "Example product" }));

app.Run();
~~~

The first route lists products. The second route includes an integer route parameter. This sample always returns a product-shaped response for an integer. A real data-backed endpoint should return 404 when the requested product does not exist.

## HTTP is stateless by default

Each request is independent unless the application uses a mechanism to associate requests, such as a cookie, token, or session. A server does not automatically remember which browser sent a previous request.

If a user signs in, the application typically issues a protected cookie or token that the client includes on later requests. The server validates it before allowing protected work. Later chapters explain authentication and authorization.

## A page request versus an API request

A browser page endpoint might return HTML:

~~~csharp
app.MapGet("/welcome", () => Results.Content(
    "<h1>Welcome</h1>", "text/html"));
~~~

An API endpoint might return an object that ASP.NET Core serializes as JSON:

~~~csharp
app.MapGet("/api/welcome", () => new
{
    Message = "Welcome",
    Ready = true
});
~~~

Returning raw HTML from a route is useful only as a tiny demonstration. Real page templates should encode dynamic values and use a structured page approach such as Razor Pages, MVC, or Blazor.

## Exercises with answers

### 1. Which method should normally read a product without changing it?

**Answer:** GET.

### 2. What is the difference between `Content-Type` and `Accept`?

**Answer:** `Content-Type` describes the format of the body being sent. `Accept` tells the server which response formats the client can accept.

### 3. Which status code commonly means that a resource was created?

**Answer:** 201 Created.

### 4. What is the difference between 401 and 403?

**Answer:** 401 means valid authentication is missing or unavailable. 403 means the authenticated identity is not permitted to perform the operation.

### 5. Why should a GET endpoint not create an order?

**Answer:** GET is expected to be safe and may be retried, cached, prefetched, or requested by systems that expect reading only. Creating an order is a state change and should use an appropriate write operation.

### 6. If a product ID is validly formatted but no such product exists, what response is commonly appropriate?

**Answer:** 404 Not Found.

### 7. Does HTTP remember a user between two requests automatically?

**Answer:** No. HTTP requests are independent by default. The application uses cookies, tokens, or another state mechanism when it needs to associate later requests with a user.

## Coding challenge: Create a JSON addition endpoint

Create a POST endpoint at `/api/sum` that accepts two integers in a JSON request body and returns their sum. Reject a request whose values overflow an `int` with a 400 response.

### Solution

~~~csharp
var app = WebApplication.Create();

app.MapPost("/api/sum", (SumInput input) =>
{
    try
    {
        int total = checked(input.First + input.Second);
        return Results.Ok(new SumResult(total));
    }
    catch (OverflowException)
    {
        return Results.BadRequest(new
        {
            Error = "The sum is outside the supported integer range."
        });
    }
});

app.Run();

public sealed record SumInput(int First, int Second);
public sealed record SumResult(int Total);
~~~

Example request body:

~~~json
{
  "first": 12,
  "second": 30
}
~~~

The response contains `Total` equal to 42. The checked expression detects integer overflow instead of silently wrapping. ASP.NET Core binds the JSON body to the record before calling the handler.

## Chapter recap

- HTTP uses client requests and server responses.
- Methods communicate the intended operation; endpoints should respect those expectations.
- Headers describe message metadata, while a body carries submitted or returned content.
- Status codes distinguish success, invalid input, missing resources, permission failures, and unexpected errors.
- HTTP is stateless unless the application adds a state mechanism.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
