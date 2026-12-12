# Chapter 016 - Serve Static Files and Web Assets

## What is a static file?

A static file is served as stored instead of being generated for each request. Common examples include CSS stylesheets, JavaScript files, icons, and images. Static assets let the browser display and style an application.

ASP.NET Core web apps commonly keep public assets under `wwwroot`:

~~~text
wwwroot/
  index.html
  css/
    site.css
  js/
    site.js
  images/
    logo.svg
~~~

A file at `wwwroot/css/site.css` can be requested by its web path, commonly `/css/site.css` when static-file handling is configured.

## Enable static-file middleware

The static-file middleware serves files from the web root:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseStaticFiles();

app.MapGet("/status", () => "The app is running.");
app.Run();
~~~

Requests for existing static assets can be handled by the middleware before they reach later endpoints. If no file matches, processing can continue down the pipeline.

## Use a default document

`UseDefaultFiles` rewrites a request for a directory to a default file such as `index.html`. It does not serve the file by itself, so use it before `UseStaticFiles`:

~~~csharp
app.UseDefaultFiles();
app.UseStaticFiles();
~~~

Put the default document at `wwwroot/index.html`:

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Static demo</title>
  <link rel="stylesheet" href="/css/site.css">
</head>
<body>
  <main>
    <h1>Static page</h1>
    <p>This HTML file is served from the web root.</p>
  </main>
</body>
</html>
~~~

The browser loads the HTML, then asks for the stylesheet as a separate request. The path in the `href` begins at the site root.

## Add a stylesheet

Create `wwwroot/css/site.css`:

~~~css
body {
  font-family: system-ui, sans-serif;
  line-height: 1.5;
  margin: 2rem;
}

main {
  max-width: 42rem;
  margin-inline: auto;
}
~~~

Static-file middleware determines a content type from the file extension for common types. If a browser does not apply a file, inspect the request path, response status, content type, and browser developer tools.

## Static assets and generated pages

A static HTML file is sent as-is. A Razor Page or MVC view can generate HTML dynamically using server-side values. An API can return structured data. Many applications combine static assets with generated pages and API responses.

Use static files for public assets that do not need per-user authorization. Do not place confidential documents or private user uploads under `wwwroot`. A link hidden from a page is not access control because a client can request the file directly.

## Order and endpoint behavior

Middleware ordering matters. If static-file middleware finds a file and serves it, later endpoints do not process that request. Default-file middleware should run before static-file middleware so the directory path can be mapped to the default document first.

A route can still handle a different path:

~~~csharp
app.UseDefaultFiles();
app.UseStaticFiles();

app.MapGet("/api/status", () => new { State = "Ready" });
~~~

The static file `/index.html` and the API route `/api/status` are separate responsibilities.

## Cache behavior

Browsers may cache static assets. When a CSS or JavaScript file changes, a browser may still use an older cached copy for a while. Build systems often add a version or content hash to asset names. ASP.NET Core also has static-asset features that depend on the project template and framework version.

Do not disable caching for every asset without a reason. For private or user-specific data, use explicit authorization and caching rules rather than treating it as a public static file.

## Troubleshoot a missing asset

1. Confirm the file is under the expected web root.
2. Check the exact URL path and filename case.
3. Confirm static-file middleware is configured.
4. Check whether the request returns 404 or another status.
5. Inspect the content type and browser console for errors.
6. Make sure the file is not being requested from a different application path or virtual directory.

A filename mismatch such as `Site.css` versus `site.css` can behave differently across operating systems.

## Exercises with answers

### 1. Where should a public stylesheet usually be placed?

**Answer:** Under `wwwroot`, commonly at `wwwroot/css/site.css`.

### 2. Does `UseDefaultFiles` serve index.html by itself?

**Answer:** No. It selects or rewrites to the default document path. Static-file middleware must also serve the file.

### 3. Which middleware should run first, default-file or static-file middleware?

**Answer:** `UseDefaultFiles` should run before `UseStaticFiles`.

### 4. Is wwwroot a good place for private uploaded tax documents?

**Answer:** No. Files in the public web root can be requested directly. Private files need protected storage and an authorized handler.

### 5. What should you inspect when CSS does not load?

**Answer:** Check the file location, URL path, filename case, static middleware, response status, content type, and browser console.

### 6. Is static HTML dynamically populated by C# automatically?

**Answer:** No. A static file is served as stored. A server-rendered technology such as Razor Pages or MVC can generate HTML from server-side data.

### 7. Why can a browser show an older stylesheet after it changed on disk?

**Answer:** The browser may have cached the previous asset. Cache invalidation or versioned asset names can help the browser request the updated file.

## Coding challenge: Create a styled static landing page

Create a public index page with one heading and a paragraph. Add a stylesheet and configure the app so a request to the site root serves the page.

### Solution

Create `wwwroot/index.html`:

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Learning home</title>
  <link rel="stylesheet" href="/css/site.css">
</head>
<body>
  <main>
    <h1>Learning home</h1>
    <p>Static files provide public browser assets.</p>
  </main>
</body>
</html>
~~~

Create `wwwroot/css/site.css`:

~~~css
body {
  color: #172033;
  background: #f4f6fa;
  font-family: system-ui, sans-serif;
  margin: 0;
}

main {
  max-width: 48rem;
  margin: 4rem auto;
  padding: 2rem;
  background: white;
  border-radius: 0.75rem;
}
~~~

Configure `Program.cs`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseDefaultFiles();
app.UseStaticFiles();

app.Run();
~~~

A request to the local site root selects `index.html`, and the browser then requests `/css/site.css`. In a larger app, keep public assets separate from private uploads and data.

## Chapter recap

- Static files are served from the public web root.
- Use default-file handling before static-file handling when serving an index page at the root.
- Static assets are different from generated HTML and API data.
- Never rely on hiding a URL to protect a file.
- Debug missing assets by checking path, status, content type, and caching.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
