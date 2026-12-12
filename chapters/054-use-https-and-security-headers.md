# Chapter 054 - Use HTTPS and Security Headers

HTTPS uses TLS to protect data while it travels between a client and server. It helps prevent network observers from reading or changing traffic and lets the client verify the server's identity. A production app should protect sign-in, cookies, API data, and all other sensitive traffic with HTTPS.

Security headers give browsers extra instructions about how to handle a page. They add defense in depth, but they do not repair unsafe application code or replace authorization, output encoding, and secure cookie settings.

## Require encrypted traffic

For a browser application, HTTPS redirection middleware can redirect HTTP requests to HTTPS:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHttpsRedirection(options =>
{
    options.HttpsPort = 443;
});

var app = builder.Build();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.MapControllers();
app.Run();
~~~

The HTTPS endpoint and certificate must be configured by the hosting environment. Local development uses a development certificate. Production certificates and TLS termination should be managed securely by the host or a trusted proxy.

An API should be configured to accept sensitive traffic only over HTTPS. Redirecting an API request is not a substitute for secure transport because some clients may not safely follow redirects or may already have sent sensitive data over HTTP.

## Add HSTS in production

HTTP Strict Transport Security, or HSTS, tells a browser that it should use HTTPS for the site for a period of time. Configure it for production after verifying the site and every relevant subdomain work over HTTPS:

~~~csharp
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}
~~~

HSTS is a browser instruction. It does not encrypt traffic for every non-browser client. Do not enable subdomain or preload options casually. A long HSTS policy can make broken HTTP-only subdomains inaccessible in browsers until the policy expires.

If the app terminates TLS at a reverse proxy, configure forwarded headers from trusted proxies so ASP.NET Core understands the original scheme. Do not trust forwarded headers from arbitrary clients. Misconfiguration can cause redirect loops or weaken secure-cookie behavior.

## Add useful response headers

Headers can give browsers safer defaults. For example:

~~~csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";
    context.Response.Headers["X-Frame-Options"] = "DENY";

    await next();
});
~~~

`nosniff` asks browsers not to guess a different content type. A referrer policy limits what referrer information is sent. `X-Frame-Options` can reduce framing risks for older clients; modern content security policy can also set `frame-ancestors`.

Headers should be configured consistently and tested with the app's actual content. Avoid setting obsolete headers as if they provide modern protection. Remove technology-identifying headers where practical, but do not treat obscuring a framework as a security boundary.

## Use Content Security Policy carefully

Content Security Policy, or CSP, restricts where a browser may load scripts, styles, images, frames, and other resources. A restrictive policy can reduce the impact of some cross-site scripting mistakes.

A starting policy for a simple site might be:

~~~text
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
~~~

This policy may block inline scripts, styles, or resources that the application currently needs. Build a policy for the app, test it in report-only mode where appropriate, and then enforce it. Prefer nonces or hashes for scripts over allowing all inline script. Do not copy a broad policy without checking every resource the page loads.

CSP does not replace output encoding, safe DOM handling, or input validation. It is an additional browser control.

## Secure cookies with HTTPS

Authentication cookies should use secure settings:

~~~csharp
options.Cookie.HttpOnly = true;
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
options.Cookie.SameSite = SameSiteMode.Lax;
~~~

`Secure` restricts cookie transmission to HTTPS. `HttpOnly` prevents direct access from browser scripts. SameSite controls some cross-site cookie behavior. These attributes work together with antiforgery protection and correct authorization; no single attribute secures the application by itself.

## Configure TLS at the edge

In some deployments, a reverse proxy or load balancer handles public TLS and forwards requests to the app. Configure the proxy and ASP.NET Core consistently:

- The public connection uses valid HTTPS.
- Only trusted proxies can provide forwarded scheme and address headers.
- The app knows when the original request used HTTPS.
- Secure cookie and redirect decisions use the correct original scheme.
- Internal proxy-to-app traffic is protected according to the network threat model.

Do not accept `X-Forwarded-Proto` from any client and assume it is trustworthy. Restrict known proxy addresses or networks and test the deployed path.

## Test security behavior

Check that:

1. HTTP browser requests redirect as expected or are rejected where redirects are unsuitable.
2. Production responses include HSTS only over HTTPS.
3. Cookies have the expected `Secure`, `HttpOnly`, and SameSite attributes.
4. Security headers are present on the relevant responses.
5. CSP does not unintentionally block required resources.
6. Proxy-forwarded scheme information cannot be spoofed by an untrusted client.

Test both pages and error responses. Middleware order may affect whether headers appear on all response paths.

## Exercises with answers

1. **What does HTTPS protect?**
   Answer: It encrypts traffic in transit and authenticates the server through TLS certificates.

2. **Does an HTTPS redirect prevent a client from sending its first request over HTTP?**
   Answer: No. The client may already have sent data before receiving the redirect.

3. **What does HSTS tell a browser?**
   Answer: To use HTTPS for the site during the policy period.

4. **Why should HSTS subdomain and preload settings be enabled carefully?**
   Answer: They can make subdomains that do not support HTTPS inaccessible for a long time.

5. **Why should forwarded headers be trusted only from known proxies?**
   Answer: Otherwise a client can spoof the original scheme or address and affect security decisions.

6. **What does `X-Content-Type-Options: nosniff` do?**
   Answer: It asks the browser not to infer a different content type from the declared one.

7. **Does CSP replace HTML output encoding?**
   Answer: No. It is an additional browser defense, not a replacement for safe output handling.

## Solved coding challenge: add HTTPS and basic headers

Configure HTTPS redirection and add basic response headers. Enable HSTS only outside development. Assume the host has a valid HTTPS endpoint and certificate.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}

app.UseHttpsRedirection();
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";
    context.Response.Headers["X-Frame-Options"] = "DENY";
    await next();
});

app.MapGet("/", () => Results.Ok(new { message = "Secure transport is configured by the host." }));
app.Run();
~~~

For a real deployment behind a proxy, configure trusted forwarded headers before HTTPS redirection and verify the proxy's trust boundary. Add CSP only after testing the policy against the application's assets.

**Why this is a solution:** browser traffic is redirected to HTTPS, HSTS is limited to non-development environments, and common response headers are applied before endpoint responses.

## Chapter recap

- Use HTTPS for production traffic and configure valid certificates.
- HSTS helps browsers prefer HTTPS but does not protect every client.
- Configure security headers and CSP to match the actual application.
- Trust forwarded headers only from configured proxies.
- Test HTTPS, cookies, proxy behavior, and headers in the deployed environment.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
