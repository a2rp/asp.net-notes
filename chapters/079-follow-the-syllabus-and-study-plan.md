# Chapter 079 - Follow the Syllabus and Study Plan

This syllabus organizes the 79 chapters into a path from first web app to deployment. Move in order at first, then return to the topics your project needs. The goal is not to memorize every API. It is to understand the request path, data boundaries, security rules, and how to verify behavior.

## Course syllabus

### Stage 1: Web and ASP.NET Core foundations, Chapters 001-016

Learn what ASP.NET Core is, how HTTP works, what tools are needed, how to run a first app, how the host and `Program.cs` are organized, and how middleware, configuration, dependency injection, routing, static files, and logging fit together.

**Checkpoint:** Create a small app with two routes, a shared service, an environment-specific setting, and a static CSS file. Explain the order in which middleware handles a request.

### Stage 2: HTTP, Razor, and MVC, Chapters 017-027

Study requests and responses, status codes, model binding, validation, forms, Razor syntax, Razor Pages, MVC controllers and actions, views, view models, tag helpers, filters, and conventions.

**Checkpoint:** Build a form that validates on the server, returns useful errors, and displays submitted data through a view model.

### Stage 3: APIs and HTTP clients, Chapters 028-038

Learn exception handling, API design, minimal APIs, controller APIs, JSON, validation errors, OpenAPI concepts, versioning, pagination, rate limiting, and outgoing HTTP requests.

**Checkpoint:** Build a JSON API with validation, pagination, consistent error responses, and one test for a successful request and one invalid request.

### Stage 4: Data access and application structure, Chapters 039-047

Compare data access approaches, configure EF Core, create entities and contexts, apply migrations, build CRUD workflows, model relationships, write LINQ queries, handle transactions and concurrency, and separate service or application logic.

**Checkpoint:** Persist a small catalog, query it asynchronously, add a relationship, and explain how a migration changes the schema.

### Stage 5: Identity, security, and caching, Chapters 048-059

Study authentication and authorization, ASP.NET Core Identity, cookies, roles and policies, bearer tokens, secrets and Data Protection, HTTPS, security headers, CORS, CSRF, XSS, file handling, session state, and caching.

**Checkpoint:** Protect an endpoint, validate access to an individual record, store secrets outside source control, and explain which caching decisions might expose private data.

### Stage 6: Real-time apps, Blazor, localization, and accessibility, Chapters 060-065

Learn SignalR, Blazor applications and components, parameters, forms, validation, rendering, interactivity, localization, and accessibility.

**Checkpoint:** Build a small interactive view with validated input, accessible labels, and a clear empty or error state. Describe where server and browser responsibilities differ.

### Stage 7: Tests, health, operations, and performance, Chapters 066-070

Write unit and integration tests, verify HTTP endpoints and data access, configure health checks, use structured logs, interpret metrics and traces, protect error details, and improve performance based on measurement.

**Checkpoint:** Test a failing validation case and a successful API request, add readiness and liveness checks, and use logs to find a deliberately introduced error.

### Stage 8: Publish, host, and deploy, Chapters 071-074

Compare deployment modes, configure reverse proxies or IIS, containerize the app, and build a CI/CD release path with environment-specific settings and approval points.

**Checkpoint:** Publish the app, run it in a staging-like environment, verify health and key flows, and write down how to roll back the application and handle a database change.

### Stage 9: Capstones and review, Chapters 075-079

Build the MVC task tracker, build a secure JSON API, review concepts with solved questions, use the glossary, and follow this study plan.

**Checkpoint:** Explain the architecture of one capstone, demonstrate both a permitted and denied operation, and identify what you would monitor after deployment.

## A practical weekly routine

For each study session:

1. Read one chapter and write a three-sentence summary in your own words.
2. Type each code example into a small project rather than only copying it.
3. Change one value or behavior and predict the result before running it.
4. Attempt each exercise before reading its answer.
5. Complete the coding challenge and run the app or test that proves it works.
6. Commit your own practice project with a message describing the behavior added.
7. Revisit missed questions after a day or two.

A reasonable pace is one or two chapters per session. Spend extra sessions on authentication, data modeling, testing, and deployment because errors in those areas can affect real users or data.

## Capstone completion checklist

- The app has a clear data model and validates user input on the server.
- Routes and status codes are consistent.
- User identity and resource ownership are checked for each protected operation.
- Database access is asynchronous and secrets are configured outside source control.
- Important behavior has automated tests.
- Public errors are safe; logs contain enough structured context without secrets.
- Health checks, deployment configuration, and rollback steps are documented.
- Accessibility and localization needs have been considered for the target audience.

## Exercises with answers

1. **Should a beginner start by building an authentication system before learning request routing?**
   **Answer:** No. First understand the request pipeline and routes, then add authentication and authorization with those foundations.
2. **What should you do when an example builds but you cannot explain the middleware order?**
   **Answer:** Trace a request through the pipeline, inspect each middleware's job, and repeat the exercise until you can explain the order.
3. **Why does the plan include tests before deployment topics?**
   **Answer:** Tests provide repeatable evidence that behavior works and can be run before producing or deploying an artifact.
4. **When should you optimize performance?**
   **Answer:** After measuring a real bottleneck and defining how to compare the result.
5. **What evidence should a capstone include?**
   **Answer:** Working user flows, automated tests, access-control checks, safe configuration, and deployment verification.

## Solved coding challenge

**Challenge:** Create a four-week schedule that covers all stages while reserving extra time for security and deployment. Include a checkpoint for each week.

**Solution:**

- **Week 1:** Chapters 001-027. Build a form-based MVC app and explain its request flow.
- **Week 2:** Chapters 028-047. Add a JSON API, validation, pagination, database persistence, and integration tests.
- **Week 3:** Chapters 048-070. Add identity-aware authorization, secure configuration, health checks, logging, and measured performance improvements.
- **Week 4:** Chapters 071-079. Publish and deploy to a staging-like environment, complete both capstones, review the quiz, and write a rollback checklist.

At the end of each week, demonstrate the checkpoint from that stage without reading the chapter while presenting it. If an important security or data-handling concept is unclear, spend more time there rather than rushing to the next week.

**Why this is a solution:** The plan includes every stage, gives security and operations substantial practice time, and uses a concrete demonstration as the weekly completion signal.

## Chapter recap

- Study the chapters in order until the request, data, and security foundations are clear.
- Use checkpoints to turn reading into working behavior.
- Attempt questions before reading their solutions.
- Measure, test, and document the behavior of a capstone.
- Adjust the schedule to your pace while keeping security and deployment practice.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
