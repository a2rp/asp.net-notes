# Chapter 052 - Protect APIs with Bearer Tokens

A bearer token is a credential that grants access to the person or application presenting it. The word bearer means that anyone holding the token may be able to use it, so treat it like a password. Send it only over HTTPS, keep it out of logs and URLs, and use short, appropriate lifetimes.

ASP.NET Core can validate bearer tokens issued by a trusted identity provider. An API normally validates tokens; it should not invent its own token issuer or accept unsigned tokens.

## Send a token in the Authorization header

A client commonly sends a token like this:

~~~http
GET /api/profile HTTP/1.1
Authorization: Bearer eyJ...token-value...
~~~

Do not put bearer tokens in query parameters. URLs can be recorded in browser history, proxy logs, analytics, and referrer information. Do not send a token over an unencrypted connection.

## Configure JWT bearer validation

Install the JWT bearer authentication package for the target framework and configure the API with the trusted authority and expected audience:

~~~csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;

var builder = WebApplication.CreateBuilder(args);
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Authentication:Authority"];
        options.Audience = builder.Configuration["Authentication:Audience"];
        options.RequireHttpsMetadata = true;
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/api/profile", (ClaimsPrincipal user) =>
    Results.Ok(new { name = user.Identity?.Name }))
    .RequireAuthorization();
app.Run();
~~~

The authority and audience values must be configured for the actual identity provider and API. The authentication handler obtains signing keys and metadata according to the provider configuration and validates the token. Do not copy a random authority or audience value from an example into a real system.

A valid token must have a trusted signature, expected issuer, expected audience, and a valid lifetime. Use the identity provider's secure metadata and key-rotation support. Do not disable signature, issuer, audience, or expiration validation to make a development request pass.

## Authentication and authorization are separate

Bearer validation establishes an authenticated principal. The API still needs authorization rules:

~~~csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("ReadCourses", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("scope", "courses.read"));
});

app.MapGet("/api/courses", () => Results.Ok(Array.Empty<string>()))
    .RequireAuthorization("ReadCourses");
~~~

The token issuer must issue the expected claim in a format the handler recognizes. Claim names and scope representations vary between identity providers. Inspect validated claims in a safe development environment and document the API's required permission.

A token with a valid signature may still be inappropriate for this API if its audience is different. Do not accept a token issued for another application just because it is signed by the same organization.

## Understand access tokens and identity tokens

An access token is intended to authorize access to a resource server such as an API. An identity token is intended to convey sign-in information to a client application. They serve different purposes. Do not send an identity token to an API as if it were an access token.

The API should validate the token according to the access-token contract created by the trusted identity provider. The API should not trust a token's claims until its signature and required validation checks have succeeded.

## Do not create ad hoc tokens

Token issuance involves secure keys, lifetimes, issuer and audience values, key rotation, refresh flows, revocation choices, and client types. Creating a token by base64-encoding JSON does not make it secure. Do not hard-code signing keys in source code or issue tokens without a trusted identity system.

Use an established identity provider or a supported framework flow for issuing tokens. Keep issuer and API responsibilities clear: the issuer authenticates clients and creates tokens; the API validates them and enforces authorization.

## Handle 401 and 403 responses

A missing, expired, malformed, or invalid token should result in 401 Unauthorized. A valid token without the required permission should result in 403 Forbidden. Do not return success data and rely on the client to ignore it.

When multiple authentication schemes exist, configure policies to select the intended scheme. A cookie redirect is usually inappropriate for an API client that expects JSON status responses.

## Plan token storage and client behavior

Tokens should be held in the safest storage available for the client type. Browser applications need careful design because browser-accessible storage can be exposed by script injection. Consider a server-side session or backend-for-frontend pattern for browser clients when suitable.

Never log complete access or refresh tokens. Redact authorization headers from application, proxy, and diagnostic logs. Limit who can access logs and define retention rules.

## Exercises with answers

1. **Where should a bearer token be sent?**
   Answer: In the `Authorization` header using the Bearer scheme.

2. **Why should a token not be placed in a URL?**
   Answer: URLs may be stored in logs, browser history, and other systems.

3. **Name four checks expected for JWT access tokens.**
   Answer: Signature, issuer, audience, and expiration/lifetime.

4. **What is the difference between a 401 and a 403 for a bearer API?**
   Answer: 401 means the token is absent or unacceptable. 403 means authentication succeeded but authorization failed.

5. **Is an identity token the same as an access token?**
   Answer: No. They are meant for different recipients and purposes.

6. **Should an API create its own token by base64-encoding a JSON object?**
   Answer: No. That does not provide a trusted signature or a secure token protocol.

7. **Should a valid token for a different API audience be accepted?**
   Answer: No. The audience must match the API's intended recipient.

## Solved coding challenge: require a course-read scope

Configure a bearer scheme and protect the course list with a policy requiring an authenticated principal and a `courses.read` scope claim.

~~~csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication.JwtBearer;

var builder = WebApplication.CreateBuilder(args);
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Authentication:Authority"];
        options.Audience = builder.Configuration["Authentication:Audience"];
        options.RequireHttpsMetadata = true;
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CoursesRead", policy =>
        policy.RequireAuthenticatedUser()
              .RequireClaim("scope", "courses.read"));
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/api/courses", (ClaimsPrincipal user) =>
    Results.Ok(new { requestedBy = user.Identity?.Name, items = Array.Empty<string>() }))
    .RequireAuthorization("CoursesRead");
app.Run();
~~~

Set the authority and audience through protected configuration for the chosen identity provider. Verify that the provider issues the expected scope claim and that the API validates its signature and lifetime. Do not include token values in logs or examples.

**Why this is a solution:** the API validates tokens from a configured trusted authority, requires the intended audience, and separates authentication from the course-read permission policy.

## Chapter recap

- A bearer token is a credential and must be protected like a password.
- Validate signature, issuer, audience, and lifetime using a trusted identity provider.
- Use access tokens for APIs and identity tokens for sign-in clients.
- Apply authorization policies after validating the token.
- Never create ad hoc unsigned tokens or log complete credentials.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
