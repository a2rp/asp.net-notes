# Chapter 064 - Understand Blazor Rendering and Interactivity

Blazor separates rendering from interactivity. Rendering turns component state into HTML. Interactivity lets the browser send events that update component state and cause new UI output. In a Blazor Web App, render modes control whether a component renders statically, interacts through the server, or runs interactively in the browser.

Choosing a render mode affects startup, latency, hosting, data access, and what code is delivered to the client. Use the simplest mode that meets the feature's needs.

## Static server rendering

Static server rendering generates HTML on the server for an HTTP request. It can produce useful content without starting an interactive runtime. This is a good fit for mostly read-only pages and content that should load quickly.

Static markup can include forms that post back to the server, but component event handlers such as `@onclick` do not run as an interactive circuit unless interactivity is enabled. Static form handling follows the server form submission model and may require a form name depending on the template.

A component can remain static even when another part of the app is interactive. Render only the parts that need event handling when this makes the app simpler and faster.

## Interactive Server

Interactive Server handles component events on the server through a live connection. The browser sends events, and the server sends UI updates. The initial page can be prerendered as HTML before the interactive connection starts.

Advantages include keeping server-side application code and data access on the server. Tradeoffs include connection state, server memory, network latency, and reconnect behavior. A user may notice delayed interactions on a slow or unstable connection.

A Blazor circuit is not a database transaction or a durable session. It can be disconnected, paused, or restarted. Persist important data outside component memory.

## Interactive WebAssembly

Interactive WebAssembly runs component logic in the browser. The browser downloads the application runtime and assemblies. This can support rich local interaction, but startup payload size and client capability matter.

Client-side code is visible to the user. Never put secrets, privileged credentials, or authoritative business rules solely in WebAssembly. Call a protected server API for data that must remain private or decisions that must be trusted.

## Interactive Auto

Interactive Auto can use server interactivity initially and WebAssembly on later visits after client assets are available, depending on configuration. This can combine fast first interaction with client-side execution later, but it creates two execution environments to understand and test.

A component may run on the server during one phase and in the browser during another. Do not assume that server-only services, filesystem access, or database contexts are available to a WebAssembly component.

## Prerendering and interactive startup

Prerendering sends initial HTML before the interactive runtime is ready. This can improve initial page display and search visibility. A component may render once during prerendering and again when interactivity starts, so initialization code must not perform unsafe duplicate side effects.

Avoid creating a payment or sending an email simply because a component initialized. Use explicit user actions and idempotent server operations for side effects. If data is loaded during prerender, consider how it is transferred or loaded again when interactivity begins.

## Choose boundaries intentionally

A render mode can be applied to a root or to a smaller component. Boundaries should be clear:

- Static pages can contain interactive islands for specific widgets.
- Server-interactive components can use server-side services but must handle connection loss.
- WebAssembly components should call APIs for server data and cannot access server-only services directly.
- Parameters crossing render boundaries may need to be serializable and suitable for the target mode.

Do not pass a database context or arbitrary delegate from a server component to a WebAssembly component. Pass serializable data and use explicit events or API calls.

## Handle state, latency, and failures

UI state is not automatically saved. For an interactive session, a reconnect may restore some circuit state depending on configuration, but the application should not rely on this for durable business data. Store progress, orders, and important drafts persistently.

Show loading and error states for async operations. Disable duplicate actions while an operation is in progress, and handle cancellation. If a component rerenders often, avoid unnecessary work in rendering methods. Put data loading in appropriate lifecycle methods and cache only when correctness allows it.

## Use JavaScript interop deliberately

JavaScript interop can access browser APIs that are not directly represented by Blazor components. Calls require the browser runtime and should not be assumed to work during static prerendering. Use lifecycle points where a DOM element exists, and dispose event listeners or JS objects when the component is removed.

Keep interop boundaries small and avoid returning large data sets across them. Use the correct render mode and server or client service for the operation.

## Worked examples: static and interactive components

A component without an interactive render mode can render HTML on the server without wiring browser events. This is suitable for content that does not need a live event handler:

~~~razor
@page "/status"

<h1>Service status</h1>
<p>The public status summary is available.</p>
~~~

A small counter needs event handling. Register Interactive Server services and endpoints in the app setup, then opt this component into that mode:

~~~razor
@rendermode InteractiveServer

<p>Clicks: @clicks</p>
<button @onclick="AddClick">Add one</button>

@code {
    private int clicks;

    private void AddClick()
    {
        clicks++;
    }
}
~~~

The click handler runs on the server through the interactive connection. If the connection is unavailable, the button cannot update the value until interactivity is restored.

A component configured for Interactive WebAssembly runs its event code in the browser after the client runtime starts:

~~~razor
@rendermode InteractiveWebAssembly

<p>Browser-side counter: @clicks</p>
<button @onclick="() => clicks++">Add one</button>

@code {
    private int clicks;
}
~~~

The app must register the WebAssembly render mode and include the client-side project setup. Do not place credentials or trusted authorization decisions in this component, because browser-delivered code is visible to the user.

Interactive Auto can be selected when the app is configured for both supported interactive modes:

~~~razor
@rendermode InteractiveAuto
~~~

Auto is a hosting choice, not a guarantee that component state or server-only services move transparently between environments. Keep shared behavior behind a server API or a service available to the selected mode, and test the initial visit and a later visit separately.
## Test render modes

Test each configured mode for:

- Initial page output before interactive startup.
- Event handling after startup.
- A disconnected or slow connection for server interactivity.
- Browser refresh and navigation.
- Authentication and authorization of server API calls.
- Duplicate initialization and side effects during prerendering.
- Client bundle size and startup time for WebAssembly.

An event handler not firing may indicate that the component is statically rendered, the interactive runtime did not start, or a render mode was not configured on the component tree.

## Exercises with answers

1. **What does static server rendering provide?**
   Answer: HTML generated on the server without interactive event handling by default.

2. **Where does Interactive Server execute component event handlers?**
   Answer: On the server through a live connection.

3. **Can WebAssembly code keep an API secret?**
   Answer: No. Browser-delivered code is visible to users.

4. **Why can prerendering cause initialization code to run more than once?**
   Answer: The component may render once for the initial HTML and again when the interactive runtime starts.

5. **Should a payment be submitted from a component initialization method?**
   Answer: No. Side effects should follow explicit user actions and be protected against duplicate submissions.

6. **Can a WebAssembly component directly use a server database context?**
   Answer: No. It must call a server API for protected server data.

7. **What kind of state should be stored outside component memory?**
   Answer: Durable business data such as orders, progress, or important drafts.

## Solved coding challenge: choose a render mode

A public article page is mostly read-only but includes a live bookmark button for signed-in users. Keep the article statically rendered and make the bookmark control interactive through a server-side service.

~~~razor
@page "/articles/{id:int}"
@using Microsoft.AspNetCore.Components.Web

<h1>@article.Title</h1>
<p>@article.Body</p>
<BookmarkButton @rendermode="InteractiveServer" ArticleId="@article.Id" />

@code {
    [Parameter]
    public int Id { get; set; }

    private ArticleViewModel article = default!;

    protected override async Task OnParametersSetAsync()
    {
        article = await articleService.GetPublicArticleAsync(Id);
    }
}
~~~

`BookmarkButton` should call an authenticated server service only after a user action. The service must verify the current user's identity and permission. The article body is public and can be statically rendered. If the template applies interactivity globally, configure the component boundary accordingly instead of assuming this markup alone changes the app setup.

**Why this is a solution:** the page uses static rendering for public content and enables server interactivity only for the small control that needs an event. It keeps bookmark persistence and authorization on the server.

## Chapter recap

- Rendering produces HTML; interactivity processes events and updates the UI.
- Static SSR, Interactive Server, WebAssembly, and Auto have different tradeoffs.
- Prerendering can run initialization more than once, so avoid side effects there.
- Keep secrets and durable business rules on the server.
- Test each render mode, including disconnects and browser reloads.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
