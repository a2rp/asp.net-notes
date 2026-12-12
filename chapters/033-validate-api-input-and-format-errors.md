# Chapter 033 - Validate API Input and Format Errors

API clients can send malformed, missing, oversized, or nonsensical values. Server-side validation protects the application and gives clients a clear way to correct a request. Validation should happen before the application changes stored data.

Validation has layers: request parsing confirms the body can be read, model validation checks basic field rules, and business validation checks whether the operation makes sense in the current system state. Authorization is separate: it checks whether the caller may perform the operation.

## Use request DTOs with validation rules

A create request should contain only fields the client may set:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateProductRequest
{
    [Required, StringLength(80, MinimumLength = 2)]
    public string Name { get; init; } = "";

    [Range(typeof(decimal), "0.01", "100000")]
    public decimal Price { get; init; }

    [Range(0, 10000)]
    public int Quantity { get; init; }
}
~~~

Attributes can express common rules such as required values, length, numeric ranges, and email shape. They do not cover every business rule. A unique product name, for example, requires checking application data and handling a race where another request creates the same name.

Do not trust client-side validation. A caller can send a request without using the browser form or UI. Treat every value received over the network as untrusted.

## Controller API automatic model validation

With `[ApiController]`, an invalid model state automatically produces a 400 response with structured validation details:

~~~csharp
[ApiController]
[Route("api/products")]
public sealed class ProductsController : ControllerBase
{
    private readonly IProductService _products;

    public ProductsController(IProductService products)
    {
        _products = products;
    }

    [HttpPost]
    public async Task<ActionResult<ProductResponse>> Create(
        CreateProductRequest input,
        CancellationToken cancellationToken)
    {
        var created = await _products.CreateAsync(input, cancellationToken);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductResponse>> GetById(
        int id,
        CancellationToken cancellationToken)
    {
        var product = await _products.GetByIdAsync(id, cancellationToken);
        return product is null ? NotFound() : product;
    }
}
~~~

The framework performs model-state validation before `Create` executes. Keep service-level checks for rules that depend on the current state, such as uniqueness or inventory availability.

## Validate Minimal API input

For Minimal APIs, configure validation support for the framework version in use or validate explicitly. This example keeps the behavior visible in the handler:

~~~csharp
app.MapPost("/api/products", async (
    CreateProductRequest input,
    IProductService products,
    CancellationToken cancellationToken) =>
{
    var errors = Validate(input);
    if (errors.Count > 0)
    {
        return Results.ValidationProblem(errors);
    }

    var created = await products.CreateAsync(input, cancellationToken);
    return Results.Created($"/api/products/{created.Id}", created);
});

static Dictionary<string, string[]> Validate(CreateProductRequest input)
{
    var errors = new Dictionary<string, string[]>();
    if (string.IsNullOrWhiteSpace(input.Name) || input.Name.Trim().Length < 2)
    {
        errors["name"] = ["Name must have at least two characters."];
    }
    if (input.Price <= 0)
    {
        errors["price"] = ["Price must be greater than zero."];
    }
    if (input.Quantity < 0)
    {
        errors["quantity"] = ["Quantity cannot be negative."];
    }
    return errors;
}
~~~

For a larger application, call a dedicated validator or application service rather than repeating field checks. Keep validation predictable and return field keys that match the API's JSON contract.

## Separate parsing, validation, and business rules

These failures are different:

1. **Parsing or binding failure:** the request body is not valid JSON or cannot be converted to the expected type.
2. **Field validation failure:** a value is missing or outside its allowed range.
3. **Business rule failure:** the operation conflicts with current application data, such as a duplicate value.
4. **Authorization failure:** the caller is not allowed to perform the operation.

Use a consistent status and response shape for each category. Common choices include 400 for invalid input, 409 for a conflict, 401 for missing authentication, and 403 for insufficient permission. The exact contract should be documented and applied consistently.

## Return problem details safely

A Problem Details response can identify the error in a consistent structure:

~~~csharp
return Results.Problem(
    title: "Product cannot be created",
    detail: "The product name is already in use.",
    statusCode: StatusCodes.Status409Conflict,
    extensions: new Dictionary<string, object?>
    {
        ["code"] = "product_name_conflict"
    });
~~~

Use stable, non-sensitive error codes if clients need to react programmatically. Do not make clients parse a sentence to determine what happened. Do not return stack traces, database messages, internal identifiers, or personal details unnecessarily.

For validation, return field-specific errors:

~~~csharp
return Results.ValidationProblem(new Dictionary<string, string[]>
{
    ["name"] = ["Name is required."],
    ["price"] = ["Price must be greater than zero."]
});
~~~

A client can attach these messages to the matching form fields. Ensure errors do not reveal sensitive account or security information.

## Validate size and collection limits

An API must limit more than individual text length. Consider request body size, number of items in a batch, page size, nested structure depth, and execution time. Bounds protect the server from accidental or abusive high-cost requests.

Example: cap a page size before using it:

~~~csharp
app.MapGet("/api/products", (int? pageSize) =>
{
    var size = Math.Clamp(pageSize ?? 20, 1, 100);
    return Results.Ok(new { pageSize = size, items = Array.Empty<string>() });
});
~~~

Also validate that a page number is positive and avoid expensive operations over unbounded data. Body-size limits and request timeouts should be configured where appropriate for the app.

## Test validation boundaries

Test at least one valid request and each important invalid case. Check the status, response shape, and whether invalid requests avoid changing data. Include boundary values such as minimum length, maximum length, zero, negative numbers, and missing properties.

A useful test asks: if this invalid request reaches the endpoint, could it create a partial or inconsistent record? Validation should happen before side effects, and persistence should enforce important constraints as a final defense.

## Exercises with answers

1. **Should the API trust browser-side validation?**
   Answer: No. A caller can bypass the browser, so validate on the server.

2. **Which layer checks whether a name is unique in the database?**
   Answer: Business or application validation that consults current data, supported by a database constraint where appropriate.

3. **What does `[Range(0, 10000)]` accept?**
   Answer: Values from 0 through 10,000 inclusive.

4. **What does `[ApiController]` do for invalid controller model state?**
   Answer: It automatically returns a 400 validation response before executing the action.

5. **Why include a stable error code?**
   Answer: A client can react to a known machine-readable value without parsing human-readable text.

6. **Why cap page size?**
   Answer: To bound resource use and avoid accidentally returning huge responses.

7. **Which status can represent a duplicate name conflict?**
   Answer: `409 Conflict` is commonly used.

## Solved coding challenge: validate a registration request

Accept an email-like address and a display name. Reject a missing or overly long name and an invalid email shape, return field errors, and do not create data when invalid.

~~~csharp
using System.Net.Mail;

app.MapPost("/api/members", (RegisterMemberRequest input) =>
{
    var errors = new Dictionary<string, string[]>();
    var name = input.DisplayName?.Trim();
    var email = input.Email?.Trim();

    if (string.IsNullOrWhiteSpace(name) || name.Length > 60)
    {
        errors["displayName"] = ["Display name must contain 1 to 60 characters."];
    }

    if (string.IsNullOrWhiteSpace(email) || !MailAddress.TryCreate(email, out _))
    {
        errors["email"] = ["Provide a valid email address."];
    }

    if (errors.Count > 0)
    {
        return Results.ValidationProblem(errors);
    }

    // Call a registration service only after validation succeeds.
    return Results.Created("/api/members/1", new
    {
        id = 1,
        displayName = name,
        email
    });
});

record RegisterMemberRequest(string? DisplayName, string? Email);
~~~

A real application should also check for duplicate accounts, avoid revealing whether a sensitive account exists, and use a service to persist the member. This example focuses on request validation.

**Why this is a solution:** it collects field-specific errors before performing a side effect, returns a validation response for invalid input, and creates a response only after both fields pass.

## Chapter recap

- Validate server-side input before changing application state.
- Separate parsing, field validation, business rules, and authorization.
- Use request DTOs, field-specific errors, and stable machine-readable codes.
- Bound body size, page sizes, collection lengths, and other resource-consuming inputs.
- Test valid, invalid, missing, and boundary values.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
