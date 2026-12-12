# Chapter 062 - Create Blazor Components and Pass Parameters

A Blazor component is a reusable UI building block. It can receive values from a parent, render child content, raise events, and pass state through a component tree. Clear component parameters make reusable UI easier to understand and test.

A component uses a `.razor` file. The file name becomes the component name, so `CourseCard.razor` can be rendered as `<CourseCard />` from another component in scope.

## Declare component parameters

Use `[Parameter]` to receive a value from a parent:

~~~razor
<article class="course-card">
    <h2>@Title</h2>
    <p>@LessonCount lessons</p>
</article>

@code {
    [Parameter, EditorRequired]
    public string Title { get; set; } = "";

    [Parameter]
    public int LessonCount { get; set; }
}
~~~

The parent supplies parameter values:

~~~razor
<CourseCard Title="C# Basics" LessonCount="12" />
<CourseCard Title="@selectedCourse.Title" LessonCount="@selectedCourse.LessonCount" />
~~~

`EditorRequired` helps the development tooling warn when a required parameter is missing. It is not a runtime validation or security boundary. Validate data where the application receives it.

Parameters are inputs from the parent. A child component should not unexpectedly change a parent's object or parameter. If the child needs to notify the parent of a change, use an event callback.

## Raise an event with EventCallback

A child can notify its parent when the user selects an item:

~~~razor
<button @onclick="HandleClick">Select @Title</button>

@code {
    [Parameter, EditorRequired]
    public string Title { get; set; } = "";

    [Parameter]
    public EventCallback OnSelected { get; set; }

    private Task HandleClick() => OnSelected.InvokeAsync();
}
~~~

The parent handles the event:

~~~razor
<CourseSelector Title="Web Foundations" OnSelected="SelectCourse" />
<p>Selected: @selectedTitle</p>

@code {
    private string selectedTitle = "None";

    private Task SelectCourse()
    {
        selectedTitle = "Web Foundations";
        return Task.CompletedTask;
    }
}
~~~

If the child needs to pass data, use a typed callback such as `EventCallback<CourseSummary>`:

~~~razor
@code {
    [Parameter]
    public EventCallback<CourseSummary> Selected { get; set; }

    private Task SelectAsync(CourseSummary course) => Selected.InvokeAsync(course);
}
~~~

Use `EventCallback` rather than a plain `Action` when parent components need to rerender after a callback. The callback is designed to integrate with Blazor's event processing.

## Render child content

A component can accept markup from its parent using `RenderFragment`:

~~~razor
<section class="panel">
    <h2>@Title</h2>
    <div class="panel-content">
        @ChildContent
    </div>
</section>

@code {
    [Parameter]
    public string Title { get; set; } = "Details";

    [Parameter]
    public RenderFragment? ChildContent { get; set; }
}
~~~

Use it with nested markup:

~~~razor
<Panel Title="Course overview">
    <p>This course contains beginner lessons.</p>
    <a href="/courses">Browse courses</a>
</Panel>
~~~

A component can define named fragments as `RenderFragment` parameters when it needs multiple content regions, such as header, body, and footer. Do not create complex nested APIs when a simple component is enough.

## Pass data through a component tree

For values needed by many descendants, a cascading value can avoid passing the same parameter through every intermediate component:

~~~razor
<CascadingValue Value="theme">
    <CoursePage />
</CascadingValue>

@code {
    private string theme = "dark";
}
~~~

A descendant can receive it:

~~~razor
@code {
    [CascadingParameter]
    public string Theme { get; set; } = "light";
}
~~~

Use cascading values sparingly. A hidden dependency is harder to understand than an explicit parameter. Prefer explicit parameters for values used by one or two levels. Cascading values are useful for shared context such as a theme, form context, or authentication state.

## Handle repeated components with keys

When rendering repeated components, use `@key` to help Blazor associate rendered elements with items when the collection changes:

~~~razor
@foreach (var course in courses)
{
    <CourseRow @key="course.Id" Course="course" />
}
~~~

Use a stable unique key. A key helps preserve correct component identity when items are inserted, removed, or reordered. It does not make a database identifier secret or authorize access.

## Understand parameter updates and lifecycle

When a parent rerenders, a child may receive new parameters. Use `OnParametersSet` or `OnParametersSetAsync` to respond to parameter changes. Do not load expensive data every time a component rerenders without considering caching or change detection.

Avoid mutating a parameter property as if it were local state. If a component needs an editable local copy, initialize a separate field and notify the parent through a callback. For shared state, use a service or an explicit state container with clear ownership.

## Keep components focused

A good component usually has one clear UI responsibility. A very large component with many unrelated states, event handlers, and conditional branches may be easier to maintain when divided into smaller components or extracted services.

Do not split every HTML element into a component. Components have state, parameters, lifecycle, and rendering overhead. Extract them when reuse, isolation, or clarity improves.

## Exercises with answers

1. **What attribute marks a component property as input from its parent?**
   Answer: `[Parameter]`.

2. **Does `EditorRequired` validate user input at runtime?**
   Answer: No. It is a development-time aid and not a security validation mechanism.

3. **How should a child notify a parent that a user selected an item?**
   Answer: Use an `EventCallback` or typed `EventCallback<T>` parameter.

4. **What is `RenderFragment` used for?**
   Answer: It lets a component receive and render markup supplied by its parent.

5. **When are cascading parameters useful?**
   Answer: When shared context is needed by multiple descendants without repeating the same explicit parameter through every level.

6. **What does `@key` help with?**
   Answer: It helps Blazor preserve the correct identity of repeated elements when a collection changes.

7. **Should a child silently mutate a parameter value?**
   Answer: No. Keep parameters as parent-owned inputs and notify the parent through callbacks.

## Solved coding challenge: a reusable progress card

Create a card component that receives a title, progress percentage, and callback. It should clamp displayed progress to the range 0 through 100 and notify the parent when clicked.

`ProgressCard.razor`:

~~~razor
<article class="progress-card">
    <h2>@Title</h2>
    <progress max="100" value="@SafeProgress"></progress>
    <span>@SafeProgress% complete</span>
    <button @onclick="NotifySelected">Open course</button>
</article>

@code {
    [Parameter, EditorRequired]
    public string Title { get; set; } = "";

    [Parameter]
    public int Progress { get; set; }

    [Parameter]
    public EventCallback Selected { get; set; }

    private int SafeProgress => Math.Clamp(Progress, 0, 100);

    private Task NotifySelected() => Selected.InvokeAsync();
}
~~~

The parent can use `<ProgressCard Title="HTTP Basics" Progress="65" Selected="OpenCourse" />` and implement `OpenCourse` as a `Task` callback.

**Why this is a solution:** the card has explicit inputs, clamps a presentation value, and communicates user action through a callback rather than changing parent state directly.

## Chapter recap

- Parameters pass data from parents to children.
- Use event callbacks to send actions or values back to a parent.
- Use child content for reusable containers and cascading values for shared context.
- Use stable keys for repeated component instances.
- Keep component responsibilities and state ownership clear.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
