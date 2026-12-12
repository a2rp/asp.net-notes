# Chapter 032 - Return JSON and Control Serialization

JSON is a text format that APIs commonly use to exchange objects and collections. ASP.NET Core can serialize C# values to JSON responses and deserialize JSON request bodies into C# types. Serialization is the conversion from an object to a representation; deserialization is the reverse.

The JSON shape is part of the API contract. Clients depend on property names, types, null behavior, and date formats. Use purpose-built request and response DTOs, and change them carefully.

## Return JSON from an endpoint

A Minimal API can return a C# object, which ASP.NET Core serializes as JSON:

~~~csharp
app.MapGet("/api/profile", () =>
    Results.Ok(new ProfileResponse(7, "Mina Patel", "Learner")));

record ProfileResponse(int Id, string Name, string Role);
~~~

The response is typically sent with `Content-Type: application/json`. Web defaults use camel-case property names, so the C# property `Name` is represented as `name` in JSON. Clients should use the actual documented contract rather than infer property names from internal C# naming.

A controller API can return a response model in the same way:

~~~csharp
[HttpGet("{id:int}")]
public ActionResult<ProfileResponse> Get(int id)
{
    var profile = new ProfileResponse(id, "Mina Patel", "Learner");
    return Ok(profile);
}
~~~

Avoid serializing database entities directly. A response DTO lets you control which fields are public and keeps the contract independent of the persistence model.

## Accept JSON request bodies

A complex parameter can be deserialized from a JSON body:

~~~csharp
app.MapPost("/api/profiles", (CreateProfileRequest input) =>
{
    if (string.IsNullOrWhiteSpace(input.Name))
    {
        return Results.BadRequest(new { error = "Name is required." });
    }

    return Results.Created("/api/profiles/7", new ProfileResponse(7, input.Name.Trim()));
});

record CreateProfileRequest(string Name);
record ProfileResponse(int Id, string Name);
~~~

The client sends a body such as:

~~~json
{
  "name": "Mina Patel"
}
~~~

The request's `Content-Type` should identify JSON. If the body is malformed or cannot be converted to the target type, the application returns an error. For APIs using controllers with `[ApiController]`, invalid model state normally becomes an automatic 400 response.

## Use serializer options deliberately

ASP.NET Core web JSON defaults use `System.Text.Json` with common web settings. Applications can configure shared settings during service registration:

~~~csharp
using System.Text.Json;
using System.Text.Json.Serialization;

builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    options.SerializerOptions.WriteIndented = builder.Environment.IsDevelopment();
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
~~~

For MVC controllers, configure JSON options through MVC's JSON options configuration. The exact extension method depends on whether the app uses Minimal API HTTP JSON or MVC formatting. Avoid assuming that changing options for one formatter changes every other JSON path.

Do not make formatting choices casually. Indented JSON may be useful during local development but increases response size. Enum names can be more readable than numeric values, but renaming an enum can then break clients. Choose a stable public representation.

## Control what is included

A response DTO explicitly describes the public fields:

~~~csharp
public sealed record AccountSummaryResponse(
    int Id,
    string DisplayName,
    string Email);
~~~

Do not include password hashes, internal flags, private tokens, or fields that the client does not need. Serializer ignore attributes can suppress certain properties, but they should not be the only security boundary. A DTO is usually clearer because its fields are intentionally public.

A nullable property may be represented as JSON `null` by default. Decide whether the client should receive the property with a null value or whether it should be omitted. Configure omission behavior only when it is part of a deliberate contract. Clients may distinguish a missing property from a present property whose value is null.

## Handle dates, numbers, and enums

JSON has strings, numbers, booleans, null, arrays, and objects. It does not have a dedicated date type. `System.Text.Json` serializes common .NET date and time types using an ISO-style string representation. Prefer UTC timestamps for instants and be clear about whether a value is a date, a local time, or a time-zone-aware instant.

Use `decimal` for values such as prices where decimal arithmetic is appropriate. JSON numbers can be parsed differently by different client languages, so document ranges and precision. Avoid exposing floating-point behavior as an exact money contract.

Enums can be serialized as numbers or strings depending on configuration. String names are easier to inspect but create a compatibility concern if names change. Define the API contract before choosing.

## Version the contract carefully

Changing a public property name or type can break clients. Safer additive changes include adding an optional response field, when clients are designed to ignore unknown properties. Removing a property or changing its meaning is an incompatible change.

For incoming request data, tolerate only what is intentionally supported. Do not silently accept a misspelled or unexpected field if it could hide a client bug. Configure strictness intentionally and test both valid and invalid JSON.

## Avoid common serialization errors

- **Unexpected property casing:** confirm the configured naming policy and document the actual JSON name.
- **A field leaks to clients:** return a dedicated response DTO instead of a persistence entity.
- **Large object graphs recurse:** avoid returning entity graphs with bidirectional navigation properties; project to a response shape.
- **A request field is ignored:** check the JSON property name and model binding errors.
- **A date shifts unexpectedly:** specify whether the value is a date, local time, or UTC instant.
- **Enum values break clients:** treat changes to serialized names or numbers as API contract changes.

## Exercises with answers

1. **What does serialization do?**
   Answer: Converts a C# value into a JSON representation.

2. **What does deserialization do?**
   Answer: Converts JSON request data into a C# value.

3. **Why use a response DTO instead of returning a database entity?**
   Answer: It exposes only intended fields and separates the public API from the persistence schema.

4. **What is the typical web JSON property name for C# `DisplayName` under camel case?**
   Answer: `displayName`.

5. **Does JSON have a native date data type?**
   Answer: No. Dates are represented as strings or another explicitly defined representation.

6. **Why can changing an enum name be a breaking change?**
   Answer: If the API serializes enum names as strings, clients may rely on those exact values.

7. **What should an API do with password hashes in a response?**
   Answer: Never include them. Return a DTO containing only safe public fields.

## Solved coding challenge: create a stable task response

Define a response DTO and a Minimal API endpoint that returns a task with a stable camel-case JSON shape and uses a string enum representation in shared HTTP JSON options.

~~~csharp
using System.Text.Json.Serialization;

var builder = WebApplication.CreateBuilder(args);
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});

var app = builder.Build();
app.MapGet("/api/tasks/{id:int}", (int id) =>
{
    if (id != 4)
    {
        return Results.NotFound();
    }

    var task = new TaskResponse(4, "Practice JSON", TaskState.InProgress);
    return Results.Ok(task);
});
app.Run();

public sealed record TaskResponse(int Id, string Title, TaskState State);
public enum TaskState { NotStarted, InProgress, Complete }
~~~

The response JSON uses camel-case property names and renders the state as a string when the configured converter applies. In a production API, retain this shape as a documented contract and avoid renaming `InProgress` without a compatibility plan.

**Why this is a solution:** it returns a dedicated response type, uses an accurate 404 when absent, and configures a readable enum representation without exposing an entity.

## Chapter recap

- ASP.NET Core converts C# objects to JSON and JSON bodies into C# input models.
- JSON property names and formats are part of the API contract.
- Use DTOs to control public fields and avoid exposing persistence entities.
- Configure serializer behavior intentionally and consistently.
- Treat changes to names, types, dates, and enum values as contract changes.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
