# Chapter 030 - Build APIs with Minimal APIs

Minimal APIs let you define HTTP endpoints with route-mapping methods in `Program.cs` or in endpoint extension methods. They reduce ceremony for small services and focused APIs while still supporting dependency injection, route groups, filters, authentication, OpenAPI generation, and testable application services.

Minimal does not mean unstructured. A growing application should group related routes and move business behavior into services. Keep route handlers readable and avoid putting a whole application into one file.

## Create your first endpoints

A basic application maps a route and an HTTP method to a handler:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Welcome to the learning API");
app.MapGet("/api/health", () => Results.Ok(new { status = "healthy" }));

app.Run();
~~~

`MapGet` registers a GET endpoint. Similar methods include `MapPost`, `MapPut`, `MapPatch`, `MapDelete`, and `MapMethods`. The handler can return plain text, a value serialized as JSON, or an explicit result such as `Results.NotFound()`.

Use result methods that match the HTTP outcome. For a creation endpoint, return `Results.Created(location, value)`. For a successful operation without a body, return `Results.NoContent()`.

## Bind route, query, and body values

Minimal API handler parameters can bind from common request sources:

~~~csharp
app.MapGet("/api/products/{id:int}", (int id, bool includeDetails) =>
    Results.Ok(new { id, includeDetails }));
~~~

In `/api/products/8?includeDetails=true`, `id` is a route value and `includeDetails` is a query value. A complex request type is generally read from a JSON body for a POST or PUT endpoint:

~~~csharp
app.MapPost("/api/products", (CreateProductRequest input) =>
{
    if (string.IsNullOrWhiteSpace(input.Name))
    {
        return Results.BadRequest(new { error = "Name is required." });
    }

    var created = new ProductResponse(1, input.Name.Trim(), input.Price);
    return Results.Created($"/api/products/{created.Id}", created);
});

record CreateProductRequest(string Name, decimal Price);
record ProductResponse(int Id, string Name, decimal Price);
~~~

Binding rules depend on the parameter type and configured services. Use binding attributes such as `[FromRoute]`, `[FromQuery]`, or `[FromBody]` when the source needs to be clear. Validate values on the server before performing the operation.

## Return explicit results

Use `IResult` when a handler may return more than one kind of outcome:

~~~csharp
app.MapGet("/api/products/{id:int}", (int id) =>
{
    if (id < 1)
    {
        return Results.BadRequest(new { error = "Id must be positive." });
    }

    if (id != 8)
    {
        return Results.NotFound();
    }

    return Results.Ok(new ProductResponse(8, "Notebook", 4.50m));
});
~~~

`Results` provides common HTTP results. `TypedResults` provides typed result values, which can improve compile-time detail and OpenAPI descriptions. When using multiple typed results, declare an appropriate result union or return `IResult` to keep the handler's return type clear.

Do not catch unexpected exceptions inside each handler just to return the same generic error. Configure application-wide exception handling and log diagnostic details securely.

## Group related routes

Route groups share a prefix and can share metadata such as authorization requirements or filters:

~~~csharp
var api = app.MapGroup("/api/products");

api.MapGet("/", ListProducts);
api.MapGet("/{id:int}", GetProduct);
api.MapPost("/", CreateProduct);

static IResult ListProducts() => Results.Ok(new[] { "Notebook", "Pencil" });

static IResult GetProduct(int id) =>
    id == 8
        ? Results.Ok(new ProductResponse(8, "Notebook", 4.50m))
        : Results.NotFound();

static IResult CreateProduct(CreateProductRequest input) =>
    Results.Created("/api/products/9", new ProductResponse(9, input.Name, input.Price));

record CreateProductRequest(string Name, decimal Price);
record ProductResponse(int Id, string Name, decimal Price);
~~~

The group prefix combines with each route. A group can also apply authorization:

~~~csharp
var admin = app.MapGroup("/api/admin").RequireAuthorization("Administrators");
admin.MapGet("/reports", () => Results.Ok(new[] { "daily summary" }));
~~~

The policy must be registered and authentication must be configured. A group-level requirement helps make the boundary visible, but verify that public routes are not accidentally placed in a protected or unprotected group.

## Inject services into handlers

A handler can declare a registered service parameter. ASP.NET Core supplies it from dependency injection:

~~~csharp
app.MapGet("/api/products/{id:int}", async (
    int id,
    IProductService products,
    CancellationToken cancellationToken) =>
{
    var product = await products.GetByIdAsync(id, cancellationToken);
    if (product is null)
    {
        return Results.NotFound();
    }

    return Results.Ok(product);
});
~~~

Register the service in the builder, for example `builder.Services.AddScoped<IProductService, ProductService>();`. The handler coordinates the HTTP request while the service owns application behavior. Pass the cancellation token to asynchronous work so request cancellation can be respected.

A route group can be mapped in a separate extension method to organize features:

~~~csharp
public static class ProductEndpoints
{
    public static RouteGroupBuilder MapProductEndpoints(this IEndpointRouteBuilder routes)
    {
        var group = routes.MapGroup("/api/products");
        group.MapGet("/{id:int}", GetById);
        return group;
    }

    private static async Task<IResult> GetById(
        int id,
        IProductService products,
        CancellationToken cancellationToken)
    {
        var product = await products.GetByIdAsync(id, cancellationToken);
        return product is null ? Results.NotFound() : Results.Ok(product);
    }
}
~~~

Then call `app.MapProductEndpoints();` after building the app. Feature extension methods keep `Program.cs` smaller while retaining the endpoint mapping model.

## Validate request data

For simple input, validate explicitly or use a validator service. Do not assume that a type annotation always triggers validation in every framework version or API style. A simple explicit endpoint check can return a field-specific error:

~~~csharp
app.MapPost("/api/products", (CreateProductRequest input) =>
{
    if (string.IsNullOrWhiteSpace(input.Name) || input.Name.Length > 80)
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["name"] = ["Name must contain 1 to 80 characters."]
        });
    }

    if (input.Price < 0)
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["price"] = ["Price cannot be negative."]
        });
    }

    return Results.Ok(new { message = "Input is valid." });
});
~~~

For larger APIs, avoid repeating validation code in every handler. Use an application validator or a reusable endpoint filter where that is appropriate. Validation does not replace authorization or business rules.

## Add filters and metadata

Endpoint filters can run before and after a Minimal API handler. They can be useful for a focused cross-cutting concern such as input checks shared by a route group. Middleware is broader and runs in the HTTP pipeline; endpoint filters apply to mapped endpoints.

OpenAPI metadata can describe responses and request models. With supported services registered, an endpoint can add summary and response metadata to help generate API documentation. The documentation should match actual behavior, not claim a response the handler never returns.

## Exercises with answers

1. **Which method maps a GET endpoint in a Minimal API?**
   Answer: `MapGet`.

2. **What does a route group provide?**
   Answer: A shared route prefix and a place to apply common metadata, authorization, or filters.

3. **Where should reusable business logic live?**
   Answer: In an injected service or another suitable application layer, not copied into each route handler.

4. **How can a handler receive a service?**
   Answer: Add its registered service type as a handler parameter.

5. **What should happen when an item id is valid but no item exists?**
   Answer: Return `404 Not Found`.

6. **Does a Minimal API automatically validate every data annotation in every setup?**
   Answer: No. Automatic validation depends on framework version and configuration. Validate explicitly or configure appropriate support.

7. **How do endpoint filters differ from middleware?**
   Answer: Endpoint filters wrap selected endpoints. Middleware can wrap broader parts of the HTTP request pipeline.

## Solved coding challenge: a small task API

Create a route group with a GET collection endpoint and a POST endpoint. Validate the task title, return 201 with a location when created, and return 400 for invalid input.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
var tasks = new Dictionary<int, TaskItem>();
var nextId = 1;
var group = app.MapGroup("/api/tasks");

group.MapGet("/", () => Results.Ok(tasks.Values));

group.MapPost("/", (CreateTaskRequest input) =>
{
    var title = input.Title?.Trim();
    if (string.IsNullOrWhiteSpace(title) || title.Length > 120)
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["title"] = ["Title must contain 1 to 120 characters."]
        });
    }

    var task = new TaskItem(nextId++, title, false);
    tasks.Add(task.Id, task);
    return Results.Created($"/api/tasks/{task.Id}", task);
});

app.Run();

record CreateTaskRequest(string? Title);
record TaskItem(int Id, string Title, bool IsComplete);
~~~

**Why this is a solution:** the group provides a consistent prefix, the POST validates input before storage, and successful creation returns a resource location. A production app should store tasks through an injected service and handle concurrent requests safely.

## Chapter recap

- Minimal APIs map methods and routes directly to handlers.
- Handlers can bind request values and receive dependencies.
- Route groups organize features and apply shared metadata.
- Keep handlers short by delegating application behavior to services.
- Validate input explicitly and return results with accurate statuses.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
