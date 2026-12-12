# Chapter 061 - Build Interactive Apps with Blazor

Blazor is a .NET web UI framework for building interactive interfaces with Razor components and C#. Components combine markup, C# state, and event handlers. A component can render on the server, in the browser through WebAssembly, or through a mode that uses both approaches depending on the app setup.

In a Blazor Web App, a render mode determines whether a component is statically rendered or interactive and where its interactive code runs. Older project templates may use standalone Blazor Server or Blazor WebAssembly models, so follow the structure of the project you created.

## Create a Blazor Web App

The .NET CLI can create a Blazor Web App project:

~~~powershell
dotnet new blazor -o LearningPortal
cd LearningPortal
dotnet run
~~~

Choose template options for interactivity, authentication, and related features based on the application. The generated `Program.cs`, `App.razor`, and component files configure the app. Read the generated setup before changing render modes, because the required services and endpoints depend on the selected template.

## Create a Razor component

A Blazor component uses the `.razor` extension. It can combine HTML-like markup with C# expressions:

~~~razor
<h1>Hello, @Name</h1>
<p>You have opened this page @Visits times.</p>

@code {
    private string Name = "Mina";
    private int Visits = 1;
}
~~~

The component renders its values into markup. Razor encodes values by default. Keep normal output encoding for user-controlled text and avoid rendering untrusted HTML directly.

A component can also use a `@page` directive to define a route:

~~~razor
@page "/welcome"

<h1>Welcome to the learning portal</h1>
~~~

Components without `@page` can still be nested inside other components.

## Add interactivity with event handlers

Interactive components can respond to browser events such as clicks:

~~~razor
<h1>Counter</h1>
<p>Current value: @count</p>
<button @onclick="Increment">Add one</button>

@code {
    private int count;

    private void Increment()
    {
        count++;
    }
}
~~~

The component updates its state and rerenders after the event. Event handlers and component state require an interactive render mode in a Blazor Web App. Static server rendering can display the button but does not make it interactive by itself.

## Understand render modes

Blazor Web Apps support several render modes:

- **Static server rendering:** the server renders HTML for a request. The result is fast and does not require an interactive circuit or WebAssembly runtime, but event handlers do not run on the page.
- **Interactive Server:** event handling runs on the server over a live connection. The browser sends events and receives UI updates. Network latency and connection availability affect interaction.
- **Interactive WebAssembly:** the component's .NET code runs in the browser through WebAssembly. It downloads client assets and can continue local interaction after loading, but client code and data are visible to the user.
- **Interactive Auto:** the app can use server interactivity initially and WebAssembly on later visits as client assets become available, depending on configuration.

Choose the mode based on latency, offline needs, data access, startup cost, and deployment. Server interactivity does not make client input trustworthy. WebAssembly does not hide application secrets; never place credentials or private server logic in browser code.

A component can declare a render mode when the template has registered the required services:

~~~razor
@page "/counter"
@rendermode InteractiveServer

<h1>Counter</h1>
<p>@count</p>
<button @onclick="() => count++">Increment</button>

@code {
    private int count;
}
~~~

The app can also apply interactivity globally through its root component configuration. Use the project template's existing setup rather than adding render mode directives without registering the corresponding services.

## Compose components

A component can use another component as a custom element:

~~~razor
<StatusBadge IsComplete="true" />
~~~

The child component receives parameters and renders its own markup. Components help split a page into reusable units such as navigation, cards, forms, and status displays. Keep each component focused and avoid deeply nested component trees without a reason.

Use `@code` for local state and event methods. Move reusable application logic into services. A component should coordinate UI behavior rather than make itself the only place where business rules exist.

## Call services from components

Blazor components can inject registered services:

~~~razor
@inject ICourseService Courses

@if (course is null)
{
    <p>Loading course...</p>
}
else
{
    <h1>@course.Title</h1>
}

@code {
    [Parameter]
    public int Id { get; set; }

    private CourseSummary? course;

    protected override async Task OnParametersSetAsync()
    {
        course = await Courses.GetAsync(Id);
    }
}
~~~

A real service should support cancellation and report errors appropriately. The example omits error handling for brevity. In Interactive WebAssembly, the component cannot directly access a server database; it should call an API or a client-side service. In Interactive Server, a component may run on the server, but data access should still be behind an application service.

## Handle lifecycle and state

A component can run lifecycle methods when it is initialized or receives new parameters. Use `OnInitializedAsync` for one-time initialization and `OnParametersSetAsync` when loaded data depends on parameters. Do not assume the component is created only once or that it remains in memory forever.

For asynchronous loading, show a loading state, handle failures, and cancel or ignore stale requests when parameters change quickly. Avoid blocking the UI thread with synchronous waits.

Component state is not automatically durable. If the browser reloads or a server circuit disconnects, local component state may be lost. Persist important data through a server-side store or an explicit client storage approach with appropriate security.

## Use JavaScript interop selectively

Blazor can call JavaScript when browser APIs or a JavaScript-only library are needed. Use JavaScript interop deliberately and keep the boundary small. Do not use interop to bypass server-side validation or authorization. In client-side rendering, all downloaded code is inspectable by the user.

## Exercises with answers

1. **What is a Blazor component?**
   Answer: A reusable Razor UI unit that combines markup, C# state, and behavior.

2. **Does a button in static server-rendered markup automatically handle clicks in the app?**
   Answer: No. The component needs an interactive render mode for event handling.

3. **Where does Interactive Server handle component events?**
   Answer: On the server through a live connection with the browser.

4. **What is one advantage of Interactive WebAssembly?**
   Answer: Component code runs in the browser and can provide local interactions after the app loads.

5. **Should an API key be embedded in WebAssembly code?**
   Answer: No. Browser-delivered code and data are visible to users.

6. **When is `OnParametersSetAsync` useful?**
   Answer: When component data depends on a parameter that may change.

7. **Is component state durable across reloads?**
   Answer: No. Persist important data through an appropriate store.

## Solved coding challenge: an interactive reading goal

Build an interactive component that tracks completed pages, prevents negative counts, and displays progress toward a 10-page goal. Add an interactive render mode in a Blazor Web App that has the required services configured.

~~~razor
@page "/reading-goal"
@rendermode InteractiveServer

<h1>Reading goal</h1>
<p>Pages completed: @pages</p>
<p>@(pages >= Goal ? "Goal reached!" : $"{Goal - pages} pages to go")</p>
<button @onclick="AddPage">Add a page</button>
<button @onclick="RemovePage" disabled="@(!CanRemovePage)">Remove a page</button>

@code {
    private const int Goal = 10;
    private int pages;
    private bool CanRemovePage => pages > 0;

    private void AddPage() => pages++;

    private void RemovePage()
    {
        if (CanRemovePage)
        {
            pages--;
        }
    }
}
~~~

**Why this is a solution:** it keeps the count in component state, updates through event handlers, prevents values below zero, and displays the remaining goal. Add durable storage if the value must survive reloads.

## Chapter recap

- Blazor builds UI from reusable Razor components and C#.
- Render modes determine whether and where a component is interactive.
- Keep secrets and authoritative business decisions on the server.
- Use lifecycle methods for parameter-dependent loading and handle async failures.
- Persist important state outside a component when it must survive reloads.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
