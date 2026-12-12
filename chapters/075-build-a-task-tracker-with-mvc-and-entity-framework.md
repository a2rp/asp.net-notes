# Chapter 075 - Build a Task Tracker with MVC and Entity Framework

In this project, you will build a small task tracker. A user can create a task, view the list, and mark work as complete. The project combines MVC, validation, EF Core, asynchronous database access, and antiforgery protection.

## Define the task model

Create a model with only the fields the app needs. Server-side validation is important even when the form also validates in the browser.

```csharp
using System.ComponentModel.DataAnnotations;

public sealed class TaskItem
{
    public int Id { get; set; }

    [Required, StringLength(100, MinimumLength = 3)]
    public string Title { get; set; } = "";

    [StringLength(500)]
    public string? Notes { get; set; }

    public bool IsComplete { get; set; }
    public DateTime CreatedUtc { get; set; } = DateTime.UtcNow;
}
```

## Create a database context

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class TaskDbContext(DbContextOptions<TaskDbContext> options)
    : DbContext(options)
{
    public DbSet<TaskItem> Tasks => Set<TaskItem>();
}
```

Register the context using the provider selected for the application:

```csharp
builder.Services.AddDbContext<TaskDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("Tasks")));

builder.Services.AddControllersWithViews();
```

Keep the actual connection string in local or deployment configuration. Apply a migration to create the schema before using the app.

## Use a view model for form input

The form should not let a caller choose fields such as `Id`, `CreatedUtc`, or `IsComplete` when creating a task.

```csharp
public sealed class CreateTaskInput
{
    [Required, StringLength(100, MinimumLength = 3)]
    public string Title { get; set; } = "";

    [StringLength(500)]
    public string? Notes { get; set; }
}
```

## Add an MVC controller

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

public sealed class TasksController(TaskDbContext db) : Controller
{
    public async Task<IActionResult> Index(CancellationToken token)
    {
        var items = await db.Tasks.AsNoTracking()
            .OrderBy(item => item.IsComplete)
            .ThenByDescending(item => item.CreatedUtc)
            .ToListAsync(token);

        return View(items);
    }

    [HttpGet]
    public IActionResult Create() => View(new CreateTaskInput());

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(CreateTaskInput input, CancellationToken token)
    {
        if (!ModelState.IsValid)
        {
            return View(input);
        }

        var item = new TaskItem
        {
            Title = input.Title.Trim(),
            Notes = string.IsNullOrWhiteSpace(input.Notes) ? null : input.Notes.Trim()
        };

        db.Tasks.Add(item);
        await db.SaveChangesAsync(token);
        return RedirectToAction(nameof(Index));
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Complete(int id, CancellationToken token)
    {
        var item = await db.Tasks.SingleOrDefaultAsync(task => task.Id == id, token);
        if (item is null)
        {
            return NotFound();
        }

        item.IsComplete = true;
        await db.SaveChangesAsync(token);
        return RedirectToAction(nameof(Index));
    }
}
```

The state-changing action uses POST and antiforgery validation. Never use a simple GET link to update or delete records.

## Create a Razor form

`Views/Tasks/Create.cshtml` can use tag helpers to generate the form and validation fields:

```cshtml
@model CreateTaskInput

<h1>Create a task</h1>
<form asp-action="Create" method="post">
    <div asp-validation-summary="ModelOnly"></div>
    <label asp-for="Title"></label>
    <input asp-for="Title" />
    <span asp-validation-for="Title"></span>

    <label asp-for="Notes"></label>
    <textarea asp-for="Notes"></textarea>
    <span asp-validation-for="Notes"></span>

    <button type="submit">Save task</button>
</form>
```

The form tag helper adds an antiforgery token for a POST form. Keep server-side validation even if client-side scripts are enabled.

## Display tasks and complete them

`Views/Tasks/Index.cshtml` can show each task and post to the completion action:

```cshtml
@model IReadOnlyList<TaskItem>

<h1>Tasks</h1>
<a asp-action="Create">Add task</a>
<ul>
@foreach (var task in Model)
{
    <li>
        <strong>@task.Title</strong>
        @if (task.IsComplete)
        {
            <span>Complete</span>
        }
        else
        {
            <form asp-action="Complete" asp-route-id="@task.Id" method="post">
                <button type="submit">Mark complete</button>
            </form>
        }
    </li>
}
</ul>
```

Razor encodes normal text output. Avoid rendering user input as raw HTML.

## Run and verify the project

1. Register the database provider and connection string.
2. Create and apply a migration.
3. Run the app and open the task list.
4. Submit an empty title and confirm validation appears.
5. Create a valid task and confirm it appears after redirect.
6. Mark it complete and confirm the state persists after refresh.

## Exercises with answers

1. **Why use `CreateTaskInput` instead of binding directly to `TaskItem`?**
   **Answer:** It limits which properties a request can set and reduces over-posting risk.
2. **Why is `AsNoTracking` used in the list action?**
   **Answer:** The list is read-only, so change tracking is unnecessary.
3. **What should happen when `id` does not match a task?**
   **Answer:** Return `NotFound` rather than pretending the update succeeded.
4. **Why is completion a POST action?**
   **Answer:** It changes server state, so it should not be triggered by a normal link or crawler.
5. **Where should the database password go in a production deployment?**
   **Answer:** In protected deployment configuration or a managed secret store.

## Solved coding challenge

**Challenge:** Add a delete action that removes only an existing task and is protected against cross-site request forgery.

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Delete(int id, CancellationToken token)
{
    var item = await db.Tasks.SingleOrDefaultAsync(task => task.Id == id, token);
    if (item is null)
    {
        return NotFound();
    }

    db.Tasks.Remove(item);
    await db.SaveChangesAsync(token);
    return RedirectToAction(nameof(Index));
}
```

Add a form next to the task in the view:

```cshtml
<form asp-action="Delete" asp-route-id="@task.Id" method="post">
    <button type="submit">Delete</button>
</form>
```

**Why this is a solution:** The action accepts only POST, validates the antiforgery token, checks that the record exists, and then persists the deletion. The view submits a form rather than a state-changing GET link.

## Chapter recap

- Use a validated input model for user-submitted data.
- Keep EF Core operations asynchronous and pass cancellation tokens.
- Use POST plus antiforgery protection for state changes.
- Return a not-found response for unknown identifiers.
- Test validation, persistence, and behavior after refresh.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
