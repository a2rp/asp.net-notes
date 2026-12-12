# Chapter 078 - Use the ASP.NET Core Glossary

Use this glossary when a term in the course feels unfamiliar. Each definition is phrased for a beginner and includes a practical context.

## Application and HTTP terms

- **ASP.NET Core:** A .NET framework for building web apps, APIs, and real-time services.
- **Application:** The running program that handles requests and performs the behavior users need.
- **Endpoint:** A route and handler that responds to a request, such as `GET /courses`.
- **HTTP:** The request and response protocol used by browsers and web services.
- **Request:** Data sent by a client, including method, path, headers, and possibly a body.
- **Response:** Data returned by the server, including a status code, headers, and possibly a body.
- **Status code:** A numeric result such as `200`, `404`, or `500` that describes the outcome.
- **Middleware:** A component that can inspect or change a request or response as it passes through the pipeline.
- **Routing:** The process of matching a request path and method to an endpoint.
- **Model binding:** Converting request data, such as route values or JSON, into .NET values.
- **Validation:** Checking that submitted values meet application rules.
- **DTO:** A data transfer object used to define which values enter or leave an API.
- **Serialization:** Converting .NET values into a format such as JSON.
- **Razor:** A syntax for combining C# with HTML templates.
- **Razor Pages:** A page-focused ASP.NET Core approach where a page and its handler are organized together.
- **MVC:** Model-View-Controller, a pattern that separates application data, request handling, and presentation.
- **Controller:** A class that groups MVC actions or API actions.
- **View:** A template that produces HTML for a user interface.
- **Minimal API:** An approach for defining HTTP endpoints with concise route handlers.

## Dependency and data terms

- **Dependency injection:** A way to provide a class with the services it needs instead of constructing them internally.
- **Service lifetime:** How long an injected service instance is reused: transient, scoped, or singleton.
- **Singleton:** One instance is reused for the application lifetime. It must be safe for concurrent use.
- **Scoped service:** One instance is commonly created for each web request.
- **Entity:** A .NET object that represents data managed by a persistence system.
- **EF Core:** An object-relational mapper that lets a .NET app work with relational databases using .NET types and queries.
- **DbContext:** EF Core's unit of work and database session for querying and saving entities.
- **DbSet:** A context property used to query and manage a type of entity.
- **Migration:** A versioned description of a database schema change.
- **LINQ:** C# query syntax and operators for filtering, transforming, and grouping data.
- **Projection:** Selecting only the values needed for a response, often into a DTO.
- **Transaction:** A group of database operations that should succeed or fail together.
- **Concurrency:** Multiple operations attempting to use or update shared data at the same time.
- **Connection string:** Configuration that tells a data provider how to connect to a database. It may contain sensitive credentials.

## Identity and security terms

- **Authentication:** Establishing who a caller is.
- **Authorization:** Deciding what an authenticated caller is allowed to do.
- **Claim:** A value about an identity, such as a user identifier or role.
- **Role:** A named group used to organize access, such as `Editor`.
- **Policy:** A named authorization rule that can combine roles, claims, or other requirements.
- **Cookie authentication:** A browser-oriented method that stores an authentication ticket in a protected cookie.
- **Bearer token:** A credential sent with a request to prove authorization. Anyone possessing it may be able to use it, so keep it secret.
- **CSRF:** A type of attack where a browser is tricked into sending an unwanted authenticated request.
- **XSS:** A vulnerability where untrusted content is executed as script in a user's browser.
- **CORS:** A browser policy that controls whether a page from one origin may read responses from another origin.
- **HTTPS:** HTTP protected by TLS, which helps protect data in transit and authenticate the server.
- **Data Protection:** ASP.NET Core services for protecting data such as authentication cookies and antiforgery tokens.
- **Rate limiting:** Restricting how frequently a caller can use an endpoint or service.
- **Secret:** A credential or private key that should be protected and excluded from source control.

## Testing, operations, and deployment terms

- **Unit test:** A focused test of one small piece of logic in isolation.
- **Integration test:** A test that checks several components working together, often through an HTTP request.
- **Test double:** A substitute dependency used to isolate or control a test.
- **Health check:** A probe that reports whether an application or dependency is ready or responding.
- **Liveness:** Whether the application process should continue running.
- **Readiness:** Whether the application is ready to receive traffic.
- **Structured logging:** Logs with named fields rather than only free-form sentences.
- **Metric:** A numeric measurement collected over time, such as request count.
- **Trace:** A record of the path and timing of one operation through one or more components.
- **Correlation ID:** An identifier used to connect events from the same request or operation.
- **Reverse proxy:** A server that receives client traffic and forwards it to an application server.
- **Forwarded header:** A header a trusted proxy uses to describe original client or request properties.
- **Container:** An isolated process package that runs an application with its required runtime files.
- **Container image:** A reusable template from which containers are started.
- **CI:** Continuous integration, the automatic build and verification of changes.
- **CD:** Continuous delivery or deployment, the controlled publishing and release of an artifact.
- **Artifact:** A built package intended to be tested or deployed.
- **Framework-dependent deployment:** App output that relies on a compatible .NET runtime installed on its host.
- **Self-contained deployment:** App output that includes the .NET runtime for a selected platform.
- **Environment:** A configuration context such as Development, Staging, or Production.

## Quick examples

- A request `GET /courses/12` reaches a route through **routing**, then model binding converts `12` to an integer.
- The endpoint uses **dependency injection** to receive a scoped **DbContext**.
- A **projection** returns a small DTO rather than every field in the entity.
- **Authentication** identifies the caller, and **authorization** checks whether the caller owns the requested course.
- A **trace** shows a slow database span, while a **metric** shows that average request time has increased over the last hour.
- A **CI** job runs tests and creates an **artifact**; a **CD** job deploys that artifact to staging.

## Exercises with answers

1. **Which term describes deciding whether a user can delete a record: authentication or authorization?**
   **Answer:** Authorization.
2. **Which term describes a versioned schema change?**
   **Answer:** Migration.
3. **What is the difference between a metric and a trace?**
   **Answer:** A metric aggregates numeric measurements over time; a trace follows one operation across components.
4. **Which service lifetime usually provides one instance per web request?**
   **Answer:** Scoped.
5. **What should a reverse proxy's forwarded headers be trusted from?**
   **Answer:** Only known proxy addresses or networks configured as trusted.
6. **Which deployment includes a .NET runtime for a chosen platform?**
   **Answer:** Self-contained deployment.
7. **Which model should define the fields a client may submit?**
   **Answer:** A request DTO or input model.
8. **What is the difference between liveness and readiness?**
   **Answer:** Liveness indicates whether the process should keep running; readiness indicates whether it should receive traffic.

## Solved coding challenge

**Challenge:** Label each operation below with the glossary term it demonstrates.

```text
1. Convert a route string "12" into int id.
2. Check whether the caller owns note 12.
3. Select only Id and Title into an API response type.
4. Record a numeric count of created notes.
5. Follow one request from the API through a database call.
```

**Solution:**

1. Model binding.
2. Authorization.
3. Projection into a DTO.
4. Metric.
5. Trace.

**Why this is a solution:** Each phrase describes a distinct job: converting input, checking permission, shaping output, aggregating a number, and following one operation's path.

## Chapter recap

- Identify the term by the job it performs in an application.
- Authentication identifies; authorization grants or denies access.
- DTOs define data boundaries; entities represent persisted data.
- Logs, metrics, and traces provide complementary operational evidence.
- Deployment and hosting terms describe where and how the app runs.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
