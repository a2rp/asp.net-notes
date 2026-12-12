# Chapter 055 - Configure Cross-Origin Resource Sharing

Browsers apply a same-origin rule that limits how a page from one origin can read responses from another origin. An origin is the combination of scheme, host, and port. Cross-Origin Resource Sharing, or CORS, lets an API state which browser origins may make and read certain cross-origin requests.

CORS is not authentication and does not block every type of client. A command-line program can call an API regardless of browser CORS rules. Protect data with authentication and authorization as well.

## Understand a CORS request

A page served from one origin may call an API at another origin. The browser sends an `Origin` header. The API's CORS response headers tell the browser whether that page may read the response.

For some requests, the browser first sends a preflight `OPTIONS` request asking whether the method and headers are allowed. The server responds with the permitted origin, method, and headers. The browser then sends the actual request if the preflight succeeds.

CORS applies to browser behavior. It does not make a server endpoint private, and it does not stop a malicious non-browser client from sending a request.

## Configure a specific policy

Read allowed origins from environment-specific configuration and create a named policy:

~~~csharp
var allowedOrigins = builder.Configuration
    .GetSection("Cors:AllowedOrigins")
    .Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendApp", policy =>
    {
        policy.WithOrigins(allowedOrigins)
              .WithMethods("GET", "POST", "PUT", "DELETE")
              .WithHeaders("Content-Type", "Authorization");
    });
});
~~~

Populate `Cors:AllowedOrigins` with the exact origins of the trusted front-end for each environment. An origin has no path component. Avoid broad patterns unless the subdomain boundary is carefully controlled.

Apply the policy in the request pipeline after routing and before authorization:

~~~csharp
app.UseRouting();
app.UseCors("FrontendApp");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
~~~

The CORS middleware uses endpoint metadata and handles preflight behavior. Endpoint-specific policies or attributes are also possible. Choose one approach consistently and test the actual order.

For Minimal APIs, a named policy can be applied to an endpoint or route group using CORS metadata. Ensure the CORS middleware is enabled when required by the endpoint setup.

## Allow credentials carefully

Credentialed browser requests can include cookies or other credentials. When the front end must send cookies across origins, the policy must allow credentials and specify exact trusted origins:

~~~csharp
policy.WithOrigins(allowedOrigins)
      .AllowCredentials()
      .WithMethods("GET", "POST")
      .WithHeaders("Content-Type");
~~~

Do not combine `AllowAnyOrigin` with `AllowCredentials`. This is unsafe and the framework rejects the invalid wildcard combination. Even an exact origin should be trusted only if it is controlled by the application or an intended partner.

Cookie-based cross-origin requests also need appropriate cookie settings and antiforgery protection. CORS does not prevent cross-site request forgery. A browser may send some cross-origin requests even when the page cannot read their responses.

## Keep the policy narrow

Allow only the origins, methods, and headers required by the application. Avoid `AllowAnyOrigin`, `AllowAnyMethod`, and `AllowAnyHeader` as default production settings. Broad policies increase the number of browser pages that can interact with the API.

If a development front end uses a separate local port, configure that origin only for the development environment. Do not accidentally ship development origins into production.

CORS policies should be configured on the API that sends the response. Adding headers in front-end JavaScript does not grant browser permission.

## Debug CORS failures

When a browser reports a CORS error:

1. Check the exact origin, including scheme and port.
2. Inspect the preflight `OPTIONS` request when one occurs.
3. Verify the allowed methods and request headers.
4. Check middleware ordering and endpoint policy metadata.
5. Verify credentials behavior and exact origins.
6. Check whether the response redirects or fails before the CORS policy can run.

A CORS error is often shown in the browser console while the server response remains visible in network tools. Diagnose both the server response and the browser's CORS decision.

Do not try to "fix" CORS by disabling browser security or adding arbitrary wildcard headers. Correct the server's policy and the client request.

## Exercises with answers

1. **What makes up an origin?**
   Answer: Scheme, host, and port.

2. **Does CORS authenticate a caller?**
   Answer: No. It controls whether browsers allow a page to read a cross-origin response.

3. **What is a preflight request?**
   Answer: A browser `OPTIONS` request that checks whether a planned cross-origin method and headers are allowed.

4. **Should production APIs allow every origin by default?**
   Answer: No. Configure the exact trusted origins needed by the application.

5. **Can `AllowAnyOrigin` safely be combined with credentials?**
   Answer: No. Credentialed CORS requires specific allowed origins.

6. **Does CORS stop a command-line client from calling an API?**
   Answer: No. Use authentication, authorization, and other server-side controls.

7. **Does CORS replace antiforgery protection for cookie-based requests?**
   Answer: No. CORS is not a CSRF defense.

## Solved coding challenge: allow one configured front end

Create a policy that reads exact origins from configuration, permits GET and POST with JSON content type, and applies before authorization.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var frontendOrigins = builder.Configuration
    .GetSection("Cors:FrontendOrigins")
    .Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddPolicy("Frontend", policy =>
    {
        policy.WithOrigins(frontendOrigins)
              .WithMethods("GET", "POST")
              .WithHeaders("Content-Type");
    });
});
builder.Services.AddAuthentication();
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseRouting();
app.UseCors("Frontend");
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/api/status", () => Results.Ok(new { status = "ok" }));
app.Run();
~~~

Set `Cors:FrontendOrigins` to the exact trusted origins in each environment. Add `.AllowCredentials()` only if cookie credentials are required and the origins remain explicit. Configure a real authentication scheme if the API needs protected endpoints.

**Why this is a solution:** the policy is limited to configured origins, specific methods, and a specific request header, and it runs in the right place in the pipeline.

## Chapter recap

- CORS is a browser permission mechanism for cross-origin response access.
- It does not authenticate clients or replace authorization and CSRF protection.
- Allow exact trusted origins, methods, and headers.
- Credentialed requests require explicit origins and careful cookie settings.
- Diagnose the origin, preflight request, headers, and middleware order.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
