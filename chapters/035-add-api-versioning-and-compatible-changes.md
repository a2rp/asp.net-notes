# Chapter 035 - Add API Versioning and Compatible Changes

An API evolves as applications gain features and business rules change. A compatible change lets existing clients continue to work without modification. An incompatible change alters a contract in a way that may break clients, such as removing a field or changing its meaning.

Versioning gives clients a clear contract to target when incompatible changes cannot be avoided. It does not excuse careless changes or replace a migration plan.

## Prefer compatible changes when possible

Often compatible additions include:

- Adding a new endpoint without changing existing ones.
- Adding an optional response field when clients tolerate unknown fields.
- Adding an optional query parameter with a sensible default.
- Adding a new enum value only if clients are designed to handle unknown values.

Potentially breaking changes include:

- Removing or renaming a response field.
- Changing a field's type or meaning.
- Making an optional request field required.
- Changing an operation's status codes or error format unexpectedly.
- Changing authentication requirements.

Even an added response field can break clients that reject unknown values, so understand how clients parse your contract.

## Choose a versioning strategy

Common approaches include:

- **Path version:** `/api/v1/books` and `/api/v2/books`. The version is visible and easy to route.
- **Query version:** `/api/books?api-version=1`. The base resource path remains the same, but caches and links need to account for the query.
- **Header or media type version:** the client selects a version through request metadata. This keeps the path clean but is less visible when inspecting a URL.

Choose one strategy consistently and document it. Avoid supporting multiple mechanisms unless there is a clear migration need. Versioning policy includes how long old versions remain supported and how clients are notified.

## Separate incompatible contracts

With path versioning, an application can map versions to separate endpoint groups:

~~~csharp
var api = app.MapGroup("/api");

var v1 = api.MapGroup("/v1/books");
v1.MapGet("/{id:int}", (int id) =>
{
    if (id != 10)
    {
        return Results.NotFound();
    }

    return Results.Ok(new BookV1Response(10, "C# Foundations"));
});

var v2 = api.MapGroup("/v2/books");
v2.MapGet("/{id:int}", (int id) =>
{
    if (id != 10)
    {
        return Results.NotFound();
    }

    return Results.Ok(new BookV2Response(10, "C# Foundations", "Leena Rao"));
});

record BookV1Response(int Id, string Title);
record BookV2Response(int Id, string Title, string Author);
~~~

This sample demonstrates distinct response contracts. A real application should avoid duplicating the underlying business operation. Both versions can call a shared service and map its result to version-specific DTOs.

For controller APIs, route attributes can include a version path such as `api/v1/books`. Keep version-specific controllers or mapping code clear enough that a developer can see which contract is being served.

## Keep business logic shared

Do not copy all business rules into each version. A useful structure is:

1. Parse the versioned request DTO.
2. Map it to an application command or common internal model.
3. Call shared application behavior.
4. Map the result into that version's response DTO.

Versioning belongs at the API boundary. Internal service contracts can evolve separately when appropriate.

If versions have fundamentally different business behavior, keep the difference explicit and test it. Do not make a version-specific response field change the meaning of a shared service operation unexpectedly.

## Deprecate and retire responsibly

When a version must be retired:

1. Identify the affected clients and operations.
2. Announce the date and migration path.
3. Provide a replacement contract and examples.
4. Add deprecation or sunset metadata when supported by the chosen API versioning tools.
5. Monitor usage so clients are not removed while still active.
6. Retire the version only after the published support policy allows it.

Do not silently route an old version to a new contract if the behavior is incompatible. If the old route remains available, it should keep the old semantics during its support period.

## Version the contract, not every deployment

A software release can contain internal changes that do not require a new API version. A new version is for a changed public contract, not every build or deployment. Conversely, a breaking change can require a new API contract even if the server is deployed only once.

Keep OpenAPI documents for supported versions accurate. Contract tests can compare important routes and schemas. A versioned endpoint should have tests that make its expected behavior explicit.

## Exercises with answers

1. **Does adding an internal database index require a new API version?**
   Answer: No. It does not change the public contract.

2. **Can removing a response field break existing clients?**
   Answer: Yes. Clients may rely on that field.

3. **Name one common versioning strategy.**
   Answer: A version in the route path, a query parameter, or a request header/media type.

4. **Why use version-specific DTOs?**
   Answer: Each public contract can evolve independently without exposing persistence structures.

5. **Should each API version duplicate all business logic?**
   Answer: No. Share application behavior where possible and map version-specific input and output at the boundary.

6. **What should a deprecation plan communicate?**
   Answer: Which version is affected, the replacement, the migration steps, and the retirement timeline.

7. **Does every application deployment need a new API version?**
   Answer: No. Version when the public contract changes incompatibly, not for every internal release.

## Solved coding challenge: support two response shapes

Create two GET routes for the same book data. Version 1 returns id and title. Version 2 adds author. Reuse a shared sample source and return 404 when the id does not exist.

~~~csharp
var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/api/v1/books/{id:int}", (int id) =>
{
    var book = FindBook(id);
    return book is null
        ? Results.NotFound()
        : Results.Ok(new BookV1(book.Id, book.Title));
});

app.MapGet("/api/v2/books/{id:int}", (int id) =>
{
    var book = FindBook(id);
    return book is null
        ? Results.NotFound()
        : Results.Ok(new BookV2(book.Id, book.Title, book.Author));
});

BookData? FindBook(int id) => id == 1
    ? new BookData(1, "API Basics", "Mina Patel")
    : null;

app.Run();

record BookData(int Id, string Title, string Author);
record BookV1(int Id, string Title);
record BookV2(int Id, string Title, string Author);
~~~

**Why this is a solution:** both endpoints use the same underlying lookup while returning deliberately different response contracts. In a real service, move `FindBook` into an injected data or application service and document the support policy for each version.

## Chapter recap

- Prefer compatible additions when they meet the need.
- Use a documented versioning strategy for incompatible contract changes.
- Keep version-specific DTO mapping at the HTTP boundary and share business logic.
- Publish migration and retirement plans for old versions.
- Test each supported version's routes, responses, and behavior.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
