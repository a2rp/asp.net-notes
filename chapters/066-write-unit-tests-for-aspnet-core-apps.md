# Chapter 066 - Write Unit Tests for ASP.NET Core Apps

A unit test checks one small piece of behavior in isolation. It runs quickly and helps explain what the code should do. For an ASP.NET Core application, unit tests commonly cover validation, application services, mapping, and decisions that do not require a real web server or database.

Unit tests complement integration tests. They should not pretend to verify routing, middleware, authentication configuration, database translation, or other infrastructure that they do not run.

## Create a test project

The .NET CLI can create an xUnit test project and add a reference to the application project:

~~~powershell
dotnet new xunit -o LearningPortal.Tests
dotnet add LearningPortal.Tests reference LearningPortal
~~~

Add the test project to the solution if the repository uses one, then run:

~~~powershell
dotnet test
~~~

A test project includes a test framework and test SDK packages. Keep those versions compatible with the target .NET SDK. A test should be repeatable and should not depend on a developer's local database or internet connection unless it is explicitly an integration test.

## Arrange, act, and assert

A common unit test structure is:

1. Arrange inputs and dependencies.
2. Act by calling the behavior under test.
3. Assert the result.

Example validator:

~~~csharp
public sealed class CourseTitleValidator
{
    public bool IsValid(string? title)
    {
        var value = title?.Trim();
        return value is { Length: >= 3 and <= 100 };
    }
}
~~~

Test the expected cases:

~~~csharp
using Xunit;

public sealed class CourseTitleValidatorTests
{
    private readonly CourseTitleValidator _validator = new();

    [Theory]
    [InlineData("C# Basics", true)]
    [InlineData("   Web Design   ", true)]
    [InlineData("  ", false)]
    [InlineData("AB", false)]
    public void IsValid_returns_expected_result(string title, bool expected)
    {
        var actual = _validator.IsValid(title);
        Assert.Equal(expected, actual);
    }
}
~~~

`[Theory]` runs the same test logic with several inputs. Use `[Fact]` for a single fixed scenario. Test boundary values such as the minimum and maximum allowed lengths.

## Test an application service with a fake dependency

An application service can depend on an interface. A fake provides predictable behavior without a real database:

~~~csharp
public interface ICourseRepository
{
    Task<Course?> FindAsync(int id, CancellationToken cancellationToken);
}

public sealed class CourseService(ICourseRepository repository)
{
    public async Task<CourseSummary?> GetAsync(int id, CancellationToken cancellationToken)
    {
        var course = await repository.FindAsync(id, cancellationToken);
        return course is null ? null : new CourseSummary(course.Id, course.Title);
    }
}

public sealed record Course(int Id, string Title);
public sealed record CourseSummary(int Id, string Title);
~~~

Test a found and missing course:

~~~csharp
public sealed class CourseServiceTests
{
    [Fact]
    public async Task GetAsync_maps_a_found_course()
    {
        var repository = new FakeCourseRepository(new Course(4, "API Basics"));
        var service = new CourseService(repository);

        var result = await service.GetAsync(4, CancellationToken.None);

        Assert.Equal(new CourseSummary(4, "API Basics"), result);
    }

    [Fact]
    public async Task GetAsync_returns_null_when_missing()
    {
        var service = new CourseService(new FakeCourseRepository(null));

        var result = await service.GetAsync(99, CancellationToken.None);

        Assert.Null(result);
    }
}

public sealed class FakeCourseRepository(Course? course) : ICourseRepository
{
    public Task<Course?> FindAsync(int id, CancellationToken cancellationToken) =>
        Task.FromResult(course?.Id == id ? course : null);
}
~~~

A fake is a small test implementation with controlled behavior. Use mocks when they clarify a boundary, but avoid tests that assert every internal call rather than observable behavior. Too much mocking can make tests brittle when harmless implementation details change.

## Test failures as well as success

For each behavior, consider:

- a valid input,
- missing or invalid input,
- boundary values,
- a missing dependency result,
- a service failure or cancellation where relevant,
- duplicate or conflicting state.

A test should fail when the behavior is wrong. Avoid assertions that only verify an object was created or a method was called without checking the outcome that matters.

## Keep tests independent

Each unit test should set up its own data and not depend on the order in which tests run. Avoid shared mutable static state. Do not call production services, use real credentials, or depend on the current time without controlling it.

For time-dependent behavior, inject a clock abstraction or use an appropriate test time provider. For random behavior, inject a generator or assert a stable property rather than a specific random value.

## Test async code properly

Mark asynchronous tests as `async Task` and await the operation:

~~~csharp
[Fact]
public async Task CreateAsync_returns_a_created_summary()
{
    var service = new CourseCreationService(new FakeCourseWriter());

    var result = await service.CreateAsync(
        new CreateCourseInput("Web Basics"),
        CancellationToken.None);

    Assert.Equal("Web Basics", result.Title);
}
~~~

Do not use `.Result` or `.Wait()` in tests. Those calls can block threads and hide asynchronous failures.

## Know what unit tests do not prove

A validator test does not prove that the request pipeline invokes the validator. A service test with a fake repository does not prove EF Core translated a query or that a migration works. A controller unit test does not prove routing selected the expected action or that authorization middleware is active.

Use integration tests for request behavior and database provider behavior. The next chapter covers testing HTTP endpoints and data access.

## Exercises with answers

1. **What is the goal of a unit test?**
   Answer: To verify a small unit of behavior in isolation.

2. **What do Arrange, Act, and Assert mean?**
   Answer: Prepare the scenario, run the behavior, and verify the outcome.

3. **When should you use `[Theory]`?**
   Answer: When the same test should run with several data cases.

4. **Does a fake repository test prove a database query works?**
   Answer: No. It tests the service behavior against the fake, not provider query translation.

5. **Why await async operations in tests?**
   Answer: So the test observes completion and exceptions without blocking a thread.

6. **What makes a test brittle?**
   Answer: Depending on internal call details or execution order rather than observable behavior.

7. **Should unit tests use production credentials?**
   Answer: No. Keep unit tests isolated and use safe test data.

## Solved coding challenge: test a page-size rule

Create a small helper that clamps page size between 1 and 100, then test low, normal, and high values.

~~~csharp
public static class PagingRules
{
    public static int NormalizePageSize(int? requested) =>
        Math.Clamp(requested ?? 20, 1, 100);
}
~~~

~~~csharp
using Xunit;

public sealed class PagingRulesTests
{
    [Theory]
    [InlineData(null, 20)]
    [InlineData(0, 1)]
    [InlineData(25, 25)]
    [InlineData(500, 100)]
    public void NormalizePageSize_clamps_values(int? requested, int expected)
    {
        Assert.Equal(expected, PagingRules.NormalizePageSize(requested));
    }
}
~~~

Run `dotnet test` and confirm all cases pass. The test checks the observable rule at the default and both boundaries.

**Why this is a solution:** the helper is deterministic and easy to isolate, and parameterized test cases cover null, below-range, valid, and above-range values.

## Chapter recap

- Unit tests verify small deterministic behavior in isolation.
- Use fakes or mocks at meaningful boundaries, not for every internal call.
- Test success, failure, and boundary behavior.
- Await asynchronous methods and keep tests independent.
- Use integration tests for routing, middleware, database providers, and deployment behavior.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
