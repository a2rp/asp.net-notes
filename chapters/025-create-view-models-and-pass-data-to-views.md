# Chapter 025 - Create View Models and Pass Data to Views

A view model is a C# type shaped for one screen or response. It carries the values a view needs without exposing the application's internal database representation. A clear view model makes the screen's data requirements visible and keeps presentation concerns separate from persistence.

A database entity and a view model often contain different fields. A `User` entity might contain a password hash and security settings, while a profile page only needs a display name and a short description. Passing a persistence entity directly to a view can expose data by accident and tightly couple the page to the database schema.

## Design a view model around one page

A course details page might need a title, instructor name, lesson list, and an enrollment flag:

~~~csharp
public sealed record LessonRowViewModel(int Number, string Title, bool IsComplete);

public sealed record CourseDetailsViewModel(
    int Id,
    string Title,
    string InstructorName,
    IReadOnlyList<LessonRowViewModel> Lessons,
    bool CanEnroll);
~~~

This type expresses what the page needs. It does not need to mirror the database tables. For a page with editable fields, use an input view model instead of reusing the read-only page model.

Names such as `CourseDetailsViewModel`, `EditProfileInput`, and `OrderSummaryViewModel` make their use clear. Avoid a universal `DataModel` type that grows unrelated properties for every page.

## Pass a model from a controller

The controller retrieves or creates the data and passes the model to the view:

~~~csharp
public sealed class CoursesController : Controller
{
    private readonly ICourseService _courses;

    public CoursesController(ICourseService courses)
    {
        _courses = courses;
    }

    public async Task<IActionResult> Details(int id, CancellationToken cancellationToken)
    {
        var course = await _courses.GetDetailsAsync(id, cancellationToken);
        if (course is null)
        {
            return NotFound();
        }

        var viewModel = new CourseDetailsViewModel(
            course.Id,
            course.Title,
            course.Instructor.DisplayName,
            course.Lessons.Select((lesson, index) =>
                new LessonRowViewModel(index + 1, lesson.Title, lesson.IsComplete)).ToList(),
            course.IsEnrollmentOpen);

        return View(viewModel);
    }
}
~~~

The service performs the application operation. The controller maps the returned data into a page-specific model and selects the response. If the same mapping is needed in many places, use a dedicated mapper or application service rather than repeating it.

## Read a strongly typed model in Razor

The view declares the exact model type:

~~~cshtml
@model CourseDetailsViewModel
@{
    ViewData["Title"] = Model.Title;
}

<h1>@Model.Title</h1>
<p>Instructor: @Model.InstructorName</p>

@if (Model.Lessons.Count == 0)
{
    <p>Lessons will be added soon.</p>
}
else
{
    <ol>
    @foreach (var lesson in Model.Lessons)
    {
        <li>
            @lesson.Title
            <span>@(lesson.IsComplete ? "Complete" : "Not complete")</span>
        </li>
    }
    </ol>
}

@if (Model.CanEnroll)
{
    <a asp-controller="Enrollments" asp-action="Create" asp-route-courseId="@Model.Id">
        Enroll
    </a>
}
~~~

Razor's `Model` property is strongly typed. If the controller supplies the wrong type or the view expects a property that does not exist, the problem is easier to find during development.

## Choose among Model, ViewData, and ViewBag

MVC provides several ways to pass small pieces of data:

- **Model:** the primary, strongly typed data for a view. Use it for the page's meaningful content.
- **ViewData:** a string-keyed dictionary. It can hold small values such as a page title or a temporary display setting.
- **ViewBag:** a dynamic wrapper around `ViewData`. It can be concise, but misspelled property names are harder to detect.

~~~csharp
public IActionResult About()
{
    ViewData["Title"] = "About";
    ViewBag.Message = "A place to learn by building.";
    return View();
}
~~~

~~~cshtml
<h1>@ViewData["Title"]</h1>
<p>@ViewBag.Message</p>
~~~

This works for a few simple presentation values. For a page with a collection, form input, or several related fields, a typed view model is clearer and safer. Avoid putting core business data in magic strings.

`TempData` can carry a short-lived message across a redirect, for example a confirmation after saving. It is not a general storage system. Do not use it for large objects, secrets, or long-term state.

## Separate read and input models

A details page might include values the client must not set, such as an id, enrollment count, or owner name. A create form should accept only intended inputs:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateCourseInput
{
    [Required, StringLength(100, MinimumLength = 3)]
    public string Title { get; init; } = "";

    [Required, StringLength(80)]
    public string InstructorName { get; init; } = "";
}

public sealed record CourseRowViewModel(int Id, string Title, string InstructorName);
~~~

The input type prevents the caller from submitting properties such as `IsPublished = true` or `CreatedBy = 5` unless the application explicitly allows those values. After validation, the service creates or updates the domain entity according to server-side rules.

For an edit form, include only editable properties and identify the target resource through a route or a separately validated key. Always verify that the current user may edit that resource.

## Avoid overloading a view model

A common mistake is to make one model serve a list page, details page, edit form, and API response. These screens have different needs. A type used for all of them tends to collect optional fields and unclear rules.

Another mistake is placing application behavior in a view model. A model can expose derived presentation values such as a formatted label, but it should not perform database calls or make authorization decisions. Keep those operations in appropriate services and policies.

## Project a query into the view model

For a read-only list, select only the required fields:

~~~csharp
var rows = await db.Courses
    .OrderBy(course => course.Title)
    .Select(course => new CourseRowViewModel(
        course.Id,
        course.Title,
        course.Instructor.DisplayName))
    .ToListAsync(cancellationToken);

return View(rows);
~~~

Projecting in the query can reduce the amount of data loaded. Confirm that the provider can translate the projection, and avoid loading an entire entity graph when the page needs only a few fields. Details about database queries are covered later in the course.

## Exercises with answers

1. **Why not pass a database user entity directly to a public view?**
   Answer: It may expose internal fields and couples the view to the persistence schema.

2. **What should a view model represent?**
   Answer: The data a particular view or response needs.

3. **Which mechanism should carry the main typed page data?**
   Answer: The view's strongly typed `Model`.

4. **When is `ViewData` reasonable?**
   Answer: For a small piece of presentation metadata such as a title, not as the main structure for complex page data.

5. **Why use a separate input model for a create form?**
   Answer: It explicitly limits which values the client can submit and validate.

6. **What can `TempData` be useful for?**
   Answer: A brief message that must survive a redirect, such as a save confirmation.

7. **What is a benefit of projecting into a view model in a query?**
   Answer: It can retrieve only the fields the page needs instead of loading unnecessary data.

## Solved coding challenge: profile summary and edit input

Create one model for displaying a profile and a separate model for editing it. Map the service result into the display model.

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed record ProfileSummaryViewModel(
    string DisplayName,
    string Bio,
    bool IsCurrentUser);

public sealed class EditProfileInput
{
    [Required, StringLength(40, MinimumLength = 2)]
    public string DisplayName { get; init; } = "";

    [StringLength(240)]
    public string Bio { get; init; } = "";
}

public sealed class ProfileController : Controller
{
    private readonly IProfileService _profiles;

    public ProfileController(IProfileService profiles)
    {
        _profiles = profiles;
    }

    public async Task<IActionResult> Details(int id, CancellationToken cancellationToken)
    {
        var profile = await _profiles.GetAsync(id, cancellationToken);
        if (profile is null)
        {
            return NotFound();
        }

        var viewModel = new ProfileSummaryViewModel(
            profile.DisplayName,
            profile.Bio,
            profile.IsCurrentUser);

        return View(viewModel);
    }
}
~~~

The details view declares `@model ProfileSummaryViewModel` and renders the display name and bio. The edit view declares `@model EditProfileInput` and uses `asp-for` for only the editable fields. The POST action validates `ModelState` and checks edit permission before calling the service.

**Why this is a solution:** read-only display data and user-submitted fields have separate contracts. The controller maps the service result to the exact model needed for the details page.

## Chapter recap

- View models are shaped for a page or response rather than a database table.
- Pass the main page data as a strongly typed model.
- Keep display models separate from user input models when their purposes differ.
- Use `ViewData`, `ViewBag`, and `TempData` sparingly for small presentation needs.
- Project only the data a view needs and keep database work outside the view.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
