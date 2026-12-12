# Chapter 067 - Test HTTP Endpoints and Data Access

Integration tests run more of the application than unit tests. They can verify that routing, middleware, model binding, validation, authorization, serialization, and services work together. Database integration tests can also check provider behavior and persistence.

An integration test is slower than a unit test but catches wiring problems that isolated tests cannot. Keep a focused set of integration tests for important requests and data rules.

## Use WebApplicationFactory

ASP.NET Core provides `WebApplicationFactory<TEntryPoint>` for creating a test host and an `HttpClient` without starting a public web server. Add the test hosting package to the test project, then expose the top-level Program type if needed:

~~~csharp
public partial class Program { }
~~~

A basic endpoint test can look like:

~~~csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

public sealed class HealthEndpointTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public HealthEndpointTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Health_endpoint_returns_success()
    {
        using var response = await _client.GetAsync("/health");

        response.EnsureSuccessStatusCode();
        var body = await response.Content.ReadAsStringAsync();
        Assert.Contains("ok", body, StringComparison.OrdinalIgnoreCase);
    }
}
~~~

The factory starts an in-memory test server and configures the application entry point. The response still travels through the actual ASP.NET Core routing and middleware pipeline.

## Test request and response contracts

A useful API integration test checks the status and body shape:

~~~csharp
[Fact]
public async Task Missing_course_returns_not_found()
{
    using var response = await _client.GetAsync("/api/courses/999");

    Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
}
~~~

Use `PostAsJsonAsync` for a JSON request and deserialize the response when appropriate:

~~~csharp
var input = new CreateCourseRequest("Web Basics");
using var response = await _client.PostAsJsonAsync("/api/courses", input);

Assert.Equal(HttpStatusCode.Created, response.StatusCode);
Assert.NotNull(response.Headers.Location);
~~~

Test invalid input as well as success. Verify that an invalid request returns the expected error and does not create a database record. Test authorization by sending requests with no identity and with identities that lack the required policy.

## Replace production dependencies for tests

A test should not use production databases or external services. `WebApplicationFactory` can customize the host and replace registrations with test implementations. A fake service is appropriate when the test is focused on the HTTP contract. A test database is appropriate when persistence behavior is part of the test.

Use a dedicated test database and ensure each test starts from a known state. Do not point integration tests at a developer's or production database.

## Test EF Core with a relational provider

EF Core's InMemory provider does not behave exactly like a relational database. It does not verify relational constraints or SQL translation the same way. For integration tests that depend on those behaviors, use the same relational provider as production or a suitable relational test provider.

SQLite in-memory can be useful for tests, but keep its connection open for the lifetime of the test database:

~~~csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

var connection = new SqliteConnection("Data Source=:memory:");
await connection.OpenAsync();

var options = new DbContextOptionsBuilder<SchoolContext>()
    .UseSqlite(connection)
    .Options;

await using (var db = new SchoolContext(options))
{
    await db.Database.EnsureCreatedAsync();
}
~~~

An in-memory SQLite database is tied to its open connection. Disposing the connection destroys it. This sample illustrates the lifetime; a test fixture or factory can own the connection and create a fresh context for each test.

Do not use `EnsureCreated` in tests that are specifically testing migrations. Use migrations when the migration path itself is under test.

## Verify create, read, and update behavior

A data integration test can create a record through the service or HTTP endpoint, read it back, and verify persistence:

~~~csharp
[Fact]
public async Task Created_course_can_be_read_back()
{
    var create = new CreateCourseRequest("Query Foundations");
    using var created = await _client.PostAsJsonAsync("/api/courses", create);

    Assert.Equal(HttpStatusCode.Created, created.StatusCode);
    Assert.NotNull(created.Headers.Location);

    using var fetched = await _client.GetAsync(created.Headers.Location);
    fetched.EnsureSuccessStatusCode();

    var course = await fetched.Content.ReadFromJsonAsync<CourseResponse>();
    Assert.NotNull(course);
    Assert.Equal("Query Foundations", course.Title);
}
~~~

The endpoint test checks routing, JSON binding, service registration, database persistence, and response serialization together. Keep shared test data unique or isolate each test database to prevent parallel tests from interfering.

## Test authentication behavior

Protected endpoints should be tested with anonymous and authenticated requests. One approach is to replace authentication with a test authentication handler that creates a predictable test identity. Do not weaken production authentication code for the test.

Use test-only configuration and a distinct scheme. Ensure the production identity provider and credentials are never used by automated tests. Verify both allowed and denied policy outcomes.

## Avoid fragile integration tests

- Do not depend on test execution order.
- Isolate database state per test or test class.
- Avoid public external services and real payment providers.
- Wait for explicit conditions rather than arbitrary delays.
- Check status, headers, and important body fields, not the entire rendered HTML string unless markup itself is the contract.
- Dispose clients, connections, and factories according to fixture lifetime.

A test that only returns 200 may miss incorrect data, missing authorization, or a broken response contract. Assert the behavior users and clients rely on.

## Exercises with answers

1. **What does `WebApplicationFactory` provide?**
   Answer: A test host and client for exercising an ASP.NET Core app through its HTTP pipeline.

2. **Why test through an HTTP client instead of directly calling a controller?**
   Answer: It covers routing, middleware, binding, serialization, and other application wiring.

3. **Why should tests not use a production database?**
   Answer: Tests could modify real data and may be nondeterministic or expose sensitive information.

4. **Does EF Core's InMemory provider prove SQL translation works?**
   Answer: No. It does not behave like a relational provider.

5. **Why keep an in-memory SQLite connection open during a test?**
   Answer: The in-memory database exists for the lifetime of the open connection.

6. **What should be tested for a protected endpoint?**
   Answer: Anonymous access, authorized access, and authenticated access that lacks permission.

7. **Why isolate database state per test?**
   Answer: It prevents execution order and shared data from making tests flaky.

## Solved coding challenge: test a create endpoint

Write an integration test that sends a valid course request, expects 201 and a location header, then reads the created course and checks its title.

~~~csharp
[Fact]
public async Task Create_course_returns_location_and_persists_data()
{
    var input = new CreateCourseRequest("Testing Web APIs");

    using var created = await _client.PostAsJsonAsync("/api/courses", input);

    Assert.Equal(HttpStatusCode.Created, created.StatusCode);
    var location = Assert.IsType<Uri>(created.Headers.Location);

    using var response = await _client.GetAsync(location);
    response.EnsureSuccessStatusCode();

    var course = await response.Content.ReadFromJsonAsync<CourseResponse>();
    Assert.NotNull(course);
    Assert.Equal("Testing Web APIs", course.Title);
}

public sealed record CreateCourseRequest(string Title);
public sealed record CourseResponse(int Id, string Title);
~~~

The test fixture must configure an isolated database and register the application entry point. If routes return relative locations, `HttpClient` resolves them against the test server's base address.

**Why this is a solution:** it exercises the actual HTTP pipeline, checks the creation status and location, and verifies that the created record can be retrieved from the configured test store.

## Chapter recap

- Integration tests verify multiple application layers through a test host.
- Use `WebApplicationFactory` to test HTTP behavior without a public server.
- Isolate database state and avoid production credentials or external dependencies.
- Use a relational test provider when SQL and constraints matter.
- Assert status, headers, response data, authorization, and persistence behavior.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
