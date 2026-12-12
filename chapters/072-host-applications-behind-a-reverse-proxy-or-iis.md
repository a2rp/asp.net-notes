# Chapter 072 - Host Apps Behind a Reverse Proxy or IIS

ASP.NET Core apps often run behind a web server or proxy. The browser talks to the proxy, and the proxy forwards the request to the app. Correct configuration matters because the app must understand the original scheme, host, and client address without trusting forged headers from arbitrary clients.

## Request path through a proxy

```text
Browser -> Reverse proxy or IIS -> ASP.NET Core app
```

The proxy may terminate HTTPS and connect to the app over an internal network. Without forwarded-header processing, the app can incorrectly believe the request used HTTP or that every client has the proxy's IP address.

## Forwarded headers are a trust boundary

Headers such as `X-Forwarded-For` and `X-Forwarded-Proto` describe information observed by a proxy. A client can also send headers with those names. Only accept forwarded values from known, trusted proxy addresses or networks. Never configure the app to trust forwarded headers from every source without a deliberate network design.

For a known proxy, configure the middleware early, before middleware that depends on scheme or client address:

```csharp
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor |
                               ForwardedHeaders.XForwardedProto;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));
});

var app = builder.Build();
app.UseForwardedHeaders();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
```

Replace the example address with the actual proxy address from the deployment network. The forwarded headers middleware must run before HTTPS redirection, authentication, URL generation, and logging that need the original request details.

## Avoid HTTPS redirect loops

If the proxy receives HTTPS but forwards HTTP internally, the app may redirect repeatedly unless it knows the original scheme was HTTPS. Correct forwarded-proto handling lets the app make the right decision. Configure the proxy to set the header and restrict which proxy is trusted.

## Configure IIS hosting

IIS can host ASP.NET Core using the ASP.NET Core Module. In-process hosting runs the app inside the IIS worker process. Out-of-process hosting forwards requests to a separate Kestrel process. The project publish output and hosting configuration determine how the module starts the app.

For IIS deployment:

- Install the required hosting components on the server.
- Publish the application for the target host.
- Configure the IIS site, application pool, filesystem permissions, and environment variables.
- Give the app's identity only the file and network permissions it needs.
- Verify process startup logs and IIS status when the app fails to start.

IIS integration configures forwarded-header handling for its supported hosting scenario. Additional proxy layers may require explicit, restricted configuration.

## Configure a path base when needed

A proxy may mount an application beneath a prefix such as `/school`. The app and proxy must agree about that path. Use path-base configuration only when the hosting design requires it, and test generated links, redirects, static files, and route matching through the proxy. Avoid hard-coding a deployment prefix into every route.

## Forwarded host values

If the application uses a forwarded host header, validate allowed hosts. Otherwise a forged host may affect generated links, redirects, password-reset URLs, or cache keys. Configure the proxy to send only expected host values and configure the application to reject unexpected hosts.

## Deployment verification checklist

1. Send a request through the actual proxy, not directly to the app.
2. Confirm an HTTPS request remains HTTPS from the app's point of view.
3. Confirm the client address is the expected forwarded address.
4. Attempt to supply spoofed forwarded headers directly and confirm they are not trusted.
5. Check redirects and generated links for the correct host and path.
6. Confirm access logs do not store sensitive query strings unnecessarily.

## Exercises with answers

1. **Why should the app not trust `X-Forwarded-For` from every client?**
   **Answer:** A direct client can forge the header and impersonate another address.
2. **Where should forwarded-header middleware run?**
   **Answer:** Early, before middleware that uses the scheme, host, or client address.
3. **What may cause an HTTPS redirect loop behind a TLS-terminating proxy?**
   **Answer:** The app sees the proxy-to-app HTTP connection and does not process a trusted forwarded HTTPS scheme.
4. **What can an unsafe forwarded host affect?**
   **Answer:** Generated links, redirects, security decisions, and cache keys.
5. **Should a proxy address in an example be copied unchanged into production?**
   **Answer:** No. Use the actual trusted proxy address or network from the deployment environment.

## Solved coding challenge

**Challenge:** Configure one trusted proxy to forward the original client IP and scheme, then ensure the middleware runs before authentication.

```csharp
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor |
                               ForwardedHeaders.XForwardedProto;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));
});

var app = builder.Build();
app.UseForwardedHeaders();
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

**Solution notes:** The sample trusts only the stated proxy, processes forwarded values before security middleware, and does not accept arbitrary forwarded host values. Replace the private example address with the deployment's real trusted proxy address.

## Chapter recap

- A proxy changes the network path seen by the app.
- Forwarded headers must come from known, trusted proxies.
- Process forwarded scheme and address early in the pipeline.
- Configure IIS, permissions, host validation, and path base to match deployment.
- Test behavior through the real hosting path and test that spoofed headers are rejected.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
