# Chapter 038 - Call External Services with HttpClient

Web applications often call another HTTP service to retrieve data or perform an operation. ASP.NET Core applications can use `HttpClient` to send requests and read responses. Configure clients through `IHttpClientFactory` so handlers and configuration are managed consistently.

Calling another service introduces latency and failure. The remote service may be slow, unavailable, or return an error. Your application should set reasonable timeouts, pass cancellation, handle status codes, and avoid retrying unsafe operations blindly.

## Register a named HTTP client

A named client is useful when one application calls several services:

~~~csharp
builder.Services.AddHttpClient("catalog", client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:CatalogBaseAddress"]!);
    client.Timeout = TimeSpan.FromSeconds(10);
});
~~~

Store the base address in application configuration. Validate that it is present and points to the intended trusted service. Do not accept an arbitrary destination URL from a user and fetch it without strict controls, because that can create a server-side request forgery risk.

Inject `IHttpClientFactory` and create the named client where it is needed:

~~~csharp
public sealed class CatalogProxy
{
    private readonly IHttpClientFactory _clients;

    public CatalogProxy(IHttpClientFactory clients)
    {
        _clients = clients;
    }

    public async Task<IReadOnlyList<CatalogItem>> GetItemsAsync(
        CancellationToken cancellationToken)
    {
        var client = _clients.CreateClient("catalog");
        var items = await client.GetFromJsonAsync<List<CatalogItem>>(
            "api/items",
            cancellationToken);
        return items ?? [];
    }
}

public sealed record CatalogItem(int Id, string Name);
~~~

`GetFromJsonAsync` sends a GET and deserializes the response JSON. It can throw when the response is unsuccessful or the JSON is invalid, so decide where to translate and log expected failures. A nullable return value should be handled according to the service contract.

## Create a typed client

A typed client wraps one external service behind a named C# class:

~~~csharp
builder.Services.AddHttpClient<CatalogClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:CatalogBaseAddress"]!);
    client.Timeout = TimeSpan.FromSeconds(10);
});

public sealed class CatalogClient(HttpClient httpClient)
{
    public async Task<CatalogItem?> GetItemAsync(
        int id,
        CancellationToken cancellationToken)
    {
        return await httpClient.GetFromJsonAsync<CatalogItem>(
            $"api/items/{id}",
            cancellationToken);
    }
}
~~~

Register the typed client with `AddHttpClient<TClient>`. Inject it into a service that needs it. Keep typed clients focused on communication with one remote API, including its paths, serialization, and remote error handling. Avoid separately registering the same typed client in a way that replaces the factory registration.

A typed client should not be captured casually by a singleton service for a long time. Follow the client factory lifetime guidance for the application and avoid storing per-user mutable headers on a shared client.

## Send a POST request

Use JSON helpers to serialize an input value and read a JSON response:

~~~csharp
public async Task<CreateOrderResponse> CreateOrderAsync(
    CreateOrderRequest request,
    CancellationToken cancellationToken)
{
    using var response = await httpClient.PostAsJsonAsync(
        "api/orders",
        request,
        cancellationToken);

    if (!response.IsSuccessStatusCode)
    {
        throw new RemoteServiceException(
            $"Order service returned status {(int)response.StatusCode}.");
    }

    var result = await response.Content.ReadFromJsonAsync<CreateOrderResponse>(
        cancellationToken: cancellationToken);

    return result ?? throw new RemoteServiceException("Order service returned an empty response.");
}

public sealed record CreateOrderRequest(IReadOnlyList<int> ProductIds);
public sealed record CreateOrderResponse(int Id, string Status);
~~~

The `using` statement disposes the response after its content is read. In an application, use a defined exception or result type and translate remote failures into safe local responses. Do not expose the remote server's raw response body to users without validating it.

If the remote response is optional or a 404 is an expected business result, inspect the status code and handle it explicitly instead of throwing a generic exception.

## Handle failures and timeouts

Common failure cases include DNS problems, connection refusal, timeout, cancellation, a non-success HTTP status, and malformed JSON. Use cancellation tokens for outgoing calls and set timeouts appropriate to the operation.

~~~csharp
try
{
    return await catalogClient.GetItemAsync(id, cancellationToken);
}
catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
{
    throw;
}
catch (HttpRequestException exception)
{
    logger.LogWarning(exception, "Catalog request failed for item {ItemId}", id);
    return null;
}
~~~

This example distinguishes caller cancellation from a request failure. Decide whether returning null is a suitable local behavior. Do not silently hide failures if the calling operation must succeed. Log the failure once at the layer that can make a useful decision.

## Retry with care

A retry can help with temporary network failures, but it may duplicate a non-idempotent operation. Retrying a GET is generally safer than retrying a POST that creates an order. A POST retry should use a server-supported idempotency key or another duplicate-prevention design.

Use bounded retries with delays and jitter when the failure is transient. Do not retry validation errors, authentication failures, or every 5xx status without considering the service contract. Repeated retries can amplify an outage. Resilience libraries and built-in handler options change over time, so select and configure them for the application's target framework and deployment needs.

A timeout is also a budget. If the incoming request has only a few seconds left, an outgoing request should not consume more than that. Pass cancellation tokens down through the service chain.

## Configure headers safely

Set stable service-wide headers during client configuration. Put per-request values such as a correlation id on the individual request message. Do not store user-specific bearer tokens in default headers on a shared client, because another request could reuse them accidentally.

~~~csharp
using var request = new HttpRequestMessage(HttpMethod.Get, "api/profile");
request.Headers.Add("X-Request-Id", requestId);
using var response = await httpClient.SendAsync(request, cancellationToken);
~~~

Use authentication mechanisms designed for service-to-service access. Protect credentials in configuration or a secret store, rotate them, and avoid logging them.

## Test an HTTP client without a live service

A typed client can be tested with a fake or test handler that returns a controlled response. Verify the requested path, method, headers, and serialization. Test timeout and error behavior as well as the successful response.

Keep the external service behind an interface when the application needs to replace or fake it in tests. For example, controllers can depend on `ICatalogService`, while an implementation uses `CatalogClient`.

## Exercises with answers

1. **Why use `IHttpClientFactory`?**
   Answer: It centralizes client configuration and manages underlying handlers for application use.

2. **What is a typed HTTP client?**
   Answer: A focused class that wraps communication with a particular remote service and receives an `HttpClient` from the factory.

3. **Why pass a cancellation token to an outgoing call?**
   Answer: It lets the operation stop when the incoming request is cancelled or its work is no longer needed.

4. **Is retrying a create-order POST always safe?**
   Answer: No. A retry can create a duplicate unless the remote API supports idempotency or duplicate prevention.

5. **What should you do with a remote service's raw error body?**
   Answer: Validate and translate it into a safe local error; do not expose it blindly.

6. **Why avoid a user-supplied arbitrary base address?**
   Answer: It can let the server make requests to unintended internal or protected network locations.

7. **Where should a per-user authorization header be attached?**
   Answer: To the individual outgoing request, not shared default headers.

## Solved coding challenge: a typed catalog client

Create a typed client that fetches an item by id, returns null for 404, throws for other non-success statuses, and passes cancellation through.

~~~csharp
using System.Net;
using System.Net.Http.Json;

public sealed class CatalogClient(HttpClient httpClient)
{
    public async Task<CatalogItem?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken)
    {
        using var response = await httpClient.GetAsync(
            $"api/items/{id}",
            cancellationToken);

        if (response.StatusCode == HttpStatusCode.NotFound)
        {
            return null;
        }

        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<CatalogItem>(
            cancellationToken: cancellationToken);
    }
}

public sealed record CatalogItem(int Id, string Name);
~~~

Register it with `AddHttpClient<CatalogClient>` and configure a trusted base address from application settings. A caller can map null to a local 404 and handle network failures through the application's error policy.

**Why this is a solution:** it distinguishes the expected missing-item result from other HTTP errors, disposes the response, deserializes JSON, and propagates cancellation.

## Chapter recap

- Configure external calls through `IHttpClientFactory` and named or typed clients.
- Pass cancellation tokens and use realistic timeouts.
- Handle status codes, malformed data, network failures, and timeouts deliberately.
- Retry only transient failures and protect non-idempotent operations from duplicates.
- Keep destinations and credentials trusted, and attach per-user headers per request.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
