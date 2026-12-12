# Chapter 077 - Review with Exercises, Quiz, and Coding Challenges

Use this chapter to check whether you can explain and apply the core ASP.NET Core ideas from the course. Try each question before reading its answer. A good review explains why an answer is correct, not only which option to choose.

## Quick concept review

- A request passes through middleware before reaching an endpoint.
- Dependency injection supplies services to endpoints and controllers.
- Model binding converts request values into .NET types; validation checks whether they are acceptable.
- Authentication identifies a caller. Authorization decides what that caller may do.
- EF Core maps .NET objects to database operations. Migrations describe schema changes.
- Tests verify behavior at different boundaries: a unit test isolates logic, while an integration test checks connected app components.
- Production configuration, secrets, logs, and deployment output must be handled separately from local development.

## Multiple-choice quiz with answers

1. **Which middleware order is generally correct for protected endpoints?**
   - A. Authorization, authentication
   - B. Authentication, authorization
   - C. Static files, authorization, authentication
   - **Answer: B.** Authentication establishes the user's identity before authorization evaluates permissions.

2. **What should an endpoint use for a read-only EF Core list?**
   - A. `AsNoTracking()`
   - B. `RemoveRange()`
   - C. `SaveChanges()`
   - **Answer: A.** The result is not being edited, so change tracking is not needed.

3. **Which HTTP method is appropriate for creating a resource?**
   - A. GET
   - B. POST
   - C. HEAD
   - **Answer: B.** POST submits data that creates server state.

4. **What does `401` usually mean?**
   - A. The caller is not authenticated
   - B. The server is healthy
   - C. The record was deleted
   - **Answer: A.** A missing or invalid identity requires authentication.

5. **Where should production secrets live?**
   - A. In committed source code
   - B. In a protected deployment secret store
   - C. In a public error response
   - **Answer: B.** Secrets should be injected securely at runtime and access should be limited.

6. **What is a migration used for?**
   - A. To track and apply database schema changes
   - B. To encrypt every log line
   - C. To replace integration tests
   - **Answer: A.** A migration records a schema change that can be applied to a database.

7. **What distinguishes a trace from a metric?**
   - A. A trace follows one operation; a metric aggregates measurements over time
   - B. A metric contains only stack traces
   - C. They mean exactly the same thing
   - **Answer: A.** Traces show a request path while metrics summarize behavior.

8. **Why use an input DTO instead of binding an EF entity directly?**
   - A. To control which fields the caller can set
   - B. To bypass validation
   - C. To make the database public
   - **Answer: A.** A dedicated input type reduces unintended property updates.

## Short-answer exercises with solutions

1. **A form displays an error in the browser, but a caller can still submit invalid data. What is missing?**
   **Solution:** Server-side validation and a check of `ModelState.IsValid` before saving.
2. **A list endpoint returns every row and becomes slow. Name two improvements.**
   **Solution:** Add server-side pagination and project only fields the client needs. Then measure the query and add suitable indexes if evidence supports it.
3. **A user can change a note identifier and view another user's record. What is the missing check?**
   **Solution:** Apply an ownership or policy check on every record operation, ideally in the query or service layer.
4. **Why should a public health endpoint avoid detailed dependency exceptions?**
   **Solution:** Detailed output can expose infrastructure or configuration information. Keep details in protected logs.
5. **What should happen when tests fail in a release pipeline?**
   **Solution:** Stop the pipeline and do not publish or deploy the failed revision.
6. **Why does a self-contained deployment need platform-specific output?**
   **Solution:** It includes runtime files for a particular operating system and architecture.
7. **How can logs be correlated with one request?**
   **Solution:** Include a request or trace identifier and structured fields consistently across related events.
8. **What does antiforgery protection defend against in a cookie-authenticated form?**
   **Solution:** It helps prevent another site from causing a user's browser to submit an unwanted state-changing request.

## Mini debugging exercise

Consider this endpoint:

```csharp
app.MapPost("/courses", (Course course, SchoolContext db) =>
{
    db.Courses.Add(course);
    db.SaveChanges();
    return Results.Ok(course);
});
```

Problems include binding the database entity directly, synchronous database I/O, no validation handling, and returning `200` rather than a creation response. A safer shape is:

```csharp
app.MapPost("/courses", async (
    CreateCourseRequest request,
    SchoolContext db,
    CancellationToken token) =>
{
    if (string.IsNullOrWhiteSpace(request.Title) || request.Title.Length > 120)
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["title"] = ["Title is required and must be at most 120 characters."]
        });
    }

    var course = new Course { Title = request.Title.Trim() };
    db.Courses.Add(course);
    await db.SaveChangesAsync(token);
    return Results.Created($"/courses/{course.Id}", course);
});

public sealed record CreateCourseRequest(string Title);
```

For a real project, add a GET-by-ID route and use its route as the created resource location. Keep response DTOs separate if the entity has internal fields.

## Solved coding challenge

**Challenge:** Write an endpoint that returns one course by ID, returns `404` when absent, and uses asynchronous read-only data access.

```csharp
app.MapGet("/courses/{id:int}", async (
    int id,
    SchoolContext db,
    CancellationToken token) =>
{
    var course = await db.Courses
        .AsNoTracking()
        .Where(item => item.Id == id)
        .Select(item => new CourseResponse(item.Id, item.Title))
        .SingleOrDefaultAsync(token);

    return course is null ? Results.NotFound() : Results.Ok(course);
});

public sealed record CourseResponse(int Id, string Title);
```

**Why this is a solution:** The route constrains the identifier to an integer. The query is asynchronous, read-only, projects only public fields, and returns an appropriate not-found response.

## Self-assessment

Score one point for each quiz and short-answer item you can explain. Review the relevant chapter for any missed concept. A score is a guide to what to practice, not proof that a real application is production-ready.

- 14-16: Explain the key ideas and build a small project without following each line.
- 10-13: Revisit the topics where you guessed or could not explain the reasoning.
- 0-9: Review the course in order, run the examples, and answer again without looking.

## Chapter recap

- Know the request pipeline and middleware order.
- Validate input on the server and avoid binding persistence entities directly.
- Authenticate callers and authorize access to each protected resource.
- Use async data access, tests, migrations, and safe deployment configuration.
- Explain why each fix works, then prove it with a focused test.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
