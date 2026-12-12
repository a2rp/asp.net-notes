# Chapter 063 - Build Blazor Forms and Validation

Blazor forms use components such as `EditForm`, `InputText`, and `InputSelect` to bind browser controls to a C# model. Validation helps a user correct mistakes before the application saves data. Server-side business rules and authorization remain necessary even when the browser shows immediate feedback.

An `EditForm` creates an editing context for its model and coordinates field state and validation messages. For interactive components, a valid submit handler runs after form validation succeeds.

## Create a form model

Use a dedicated input model with validation attributes:

~~~csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateCourseInput
{
    [Required, StringLength(100, MinimumLength = 3)]
    public string Title { get; set; } = "";

    [Range(1, 200)]
    public int LessonCount { get; set; }

    [Required]
    public string Level { get; set; } = "Beginner";
}
~~~

This type describes form input. It should not expose internal database fields that the user must not control. Validate the same business rules in the application service before saving.

## Build an EditForm

Bind controls to model properties and include a validator and message components:

~~~razor
@using System.ComponentModel.DataAnnotations
@inject ICourseService Courses

<EditForm Model="Input" OnValidSubmit="SaveAsync">
    <DataAnnotationsValidator />
    <ValidationSummary />

    <label for="title">Course title</label>
    <InputText id="title" @bind-Value="Input.Title" />
    <ValidationMessage For="@(() => Input.Title)" />

    <label for="lesson-count">Lesson count</label>
    <InputNumber id="lesson-count" @bind-Value="Input.LessonCount" />
    <ValidationMessage For="@(() => Input.LessonCount)" />

    <label for="level">Level</label>
    <InputSelect id="level" @bind-Value="Input.Level">
        <option value="Beginner">Beginner</option>
        <option value="Intermediate">Intermediate</option>
        <option value="Advanced">Advanced</option>
    </InputSelect>
    <ValidationMessage For="@(() => Input.Level)" />

    <button type="submit" disabled="@isSaving">Save course</button>
</EditForm>

@if (message is not null)
{
    <p role="status">@message</p>
}

@code {
    private CreateCourseInput Input { get; set; } = new();
    private bool isSaving;
    private string? message;

    private async Task SaveAsync()
    {
        isSaving = true;
        message = null;
        try
        {
            await Courses.CreateAsync(Input);
            message = "Course saved.";
            Input = new CreateCourseInput();
        }
        finally
        {
            isSaving = false;
        }
    }
}
~~~

`DataAnnotationsValidator` enables data annotation validation. `ValidationSummary` displays form-level messages, while `ValidationMessage` displays errors for a particular field. `OnValidSubmit` is called when validation succeeds.

Production code should also catch expected service failures, display safe error messages, and avoid losing user input after a failed save. The service must validate business rules and authorization independently.

## Handle valid and invalid submission

`OnValidSubmit` handles only a valid model. `OnInvalidSubmit` can run when validation fails. `OnSubmit` gives the component full control, which means the handler must explicitly validate the `EditContext` before saving.

~~~razor
<EditForm EditContext="editContext" OnSubmit="SubmitAsync">
    <DataAnnotationsValidator />
    <ValidationSummary />
    <InputText @bind-Value="Input.Title" />
    <button type="submit">Save</button>
</EditForm>

@code {
    private CreateCourseInput Input = new();
    private EditContext editContext = default!;

    protected override void OnInitialized()
    {
        editContext = new EditContext(Input);
    }

    private async Task SubmitAsync(EditContext context)
    {
        if (!context.Validate())
        {
            return;
        }

        await SaveToServiceAsync(Input);
    }
}
~~~

Do not pass both `Model` and `EditContext` to the same form. When using `EditContext`, it owns the model association. Recreate the context if replacing the model and make sure event subscriptions are cleaned up when necessary.

## Add custom validation

Data annotations cover common field rules. Business validation can check rules involving multiple fields or current application state. For example, an end date must be after a start date. Add a custom validation component or validate through a service before saving.

A simple form-level check can add a message through a `ValidationMessageStore` associated with an `EditContext`. Keep the source of each rule clear. Validation that depends on a database must be repeated in the application layer because another request may change the data before save.

For static server-rendered forms, the form is submitted to the server and validation occurs there. Template and framework configuration may require a `FormName` for server form handling. Interactive forms use an event handler after the component becomes interactive. Understand which mode the page uses.

## Use the correct input component

Blazor input components integrate with the form's edit context:

- `InputText` for strings.
- `InputNumber<TValue>` for numeric values.
- `InputDate<TValue>` for dates.
- `InputCheckbox` for booleans.
- `InputSelect<TValue>` for choices.
- `InputTextArea` for longer text.

Use labels and field messages so errors are accessible. Native browser input constraints can help users, but server validation is still required.

When editing a collection, use stable keys and ensure validation messages map to the correct item if the collection changes. For more complex dynamic forms, a custom edit context or validator may be appropriate.

## Prevent duplicate submissions

Disable the submit button while a save is in progress, but do not rely on the browser for duplicate prevention. A network retry or double submission can still reach the server. Use idempotency or a database constraint for operations where duplicate records are harmful.

Show progress and recoverable error states. Do not silently discard entered data when a service call fails.

## Protect form actions

A Blazor form does not bypass authentication and authorization. Verify the current user can make the change, derive ownership from trusted identity, and validate all input in the service. For static SSR or cookie-authenticated state-changing requests, use the appropriate antiforgery protections provided by the framework and template.

## Exercises with answers

1. **What does `DataAnnotationsValidator` do?**
   Answer: It enables data annotation validation for the `EditForm` model.

2. **What does `OnValidSubmit` mean?**
   Answer: Its handler runs when form validation succeeds.

3. **Why use a form input DTO instead of a database entity?**
   Answer: It limits client-controlled fields and separates the form contract from persistence.

4. **If using `EditContext`, should the form also receive `Model`?**
   Answer: No. Use one or the other for the form's model context.

5. **Is client-side validation enough to protect a database write?**
   Answer: No. Validate in the application service and enforce critical constraints in the database.

6. **What is the difference between `OnSubmit` and `OnValidSubmit`?**
   Answer: `OnSubmit` gives the handler full control and requires explicit validation; `OnValidSubmit` is called only after the form's validation succeeds.

7. **Why should a submit button be disabled during a save?**
   Answer: It improves the user experience by reducing accidental duplicate clicks, although server-side duplicate protection may still be necessary.

## Solved coding challenge: validate a workshop form

Create an `EditForm` that collects a title and seat limit. The title must have 3 to 80 characters and the seat limit must be from 1 to 100. Display field errors and a success message.

~~~razor
<EditForm Model="Input" OnValidSubmit="SaveAsync">
    <DataAnnotationsValidator />
    <ValidationSummary />

    <label for="workshop-title">Title</label>
    <InputText id="workshop-title" @bind-Value="Input.Title" />
    <ValidationMessage For="@(() => Input.Title)" />

    <label for="seats">Seat limit</label>
    <InputNumber id="seats" @bind-Value="Input.SeatLimit" />
    <ValidationMessage For="@(() => Input.SeatLimit)" />

    <button type="submit">Create workshop</button>
</EditForm>
@if (saved)
{
    <p role="status">Workshop saved.</p>
}

@code {
    private WorkshopInput Input { get; set; } = new();
    private bool saved;

    private async Task SaveAsync()
    {
        await workshopService.CreateAsync(Input);
        saved = true;
    }

    public sealed class WorkshopInput
    {
        [Required, StringLength(80, MinimumLength = 3)]
        public string Title { get; set; } = "";

        [Range(1, 100)]
        public int SeatLimit { get; set; } = 10;
    }
}
~~~

In a production component, inject the service, handle service errors, preserve input when saving fails, and repeat critical checks in the application service.

**Why this is a solution:** the edit form binds typed controls to an input model, data annotations check field constraints, and the valid-submit handler runs only after the form passes validation.

## Chapter recap

- `EditForm` connects component inputs with an `EditContext`.
- Use data annotations and validation messages for common rules.
- Validate business rules and authorization on the server before saving.
- Understand static SSR versus interactive form behavior.
- Prevent duplicate side effects in the application, not only in the UI.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
