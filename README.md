# ASP.NET Core Notes

A beginner-friendly, chapter-based guide to building web applications and APIs with ASP.NET Core. The course starts with web and .NET foundations, then moves through middleware, pages, APIs, databases, security, testing, operations, and deployment.

The repository contains **79 chapters**. Each chapter includes clear explanations, practical examples, exercises with answers, and a solved coding challenge. Work through the material in order, run the examples in a practice project, and adapt the solutions instead of only reading them.

## Who these notes are for

These notes are for learners who want to understand how ASP.NET Core applications work and build a small project from the ground up. Basic C# and familiarity with files and a terminal will help. If C# is new, pause to practice classes, methods, collections, async methods, and nullable values as they appear.

## What you will learn

- Create and run an ASP.NET Core app with the .NET CLI.
- Understand HTTP, middleware, routing, configuration, and dependency injection.
- Build server-rendered pages with Razor Pages and MVC.
- Design APIs with validation, JSON, pagination, and useful status codes.
- Store and query data with Entity Framework Core.
- Add identity, authentication, authorization, and common security protections.
- Build real-time and interactive experiences with SignalR and Blazor.
- Test, monitor, troubleshoot, optimize, publish, and deploy an app.
- Complete an MVC task tracker and a secure JSON API as practice projects.

## Prerequisites and setup

Install a .NET SDK compatible with the target framework used by the examples. Check the available SDK from a terminal:

```text
dotnet --version
dotnet --info
```

Create and run a small practice app in a new folder:

```text
dotnet new web -o FirstAspNetApp
cd FirstAspNetApp
dotnet run
```

Open the local address printed by the running app. Stop it with `Ctrl+C`. Later chapters introduce additional tools, database providers, and hosting requirements when they are needed.

## How to study

1. Start with Chapter 001 and continue in sequence. The chapters build on earlier ideas.
2. Read the explanation, then type each example into a practice project.
3. Predict what a change will do before running the code.
4. Attempt each exercise before checking its answer.
5. Complete the coding challenge and run the app or test that proves the behavior.
6. Keep practice data disposable, especially for database and deployment exercises.
7. Revisit security and data-access chapters while building the capstone projects.

Examples are learning material. Before using a pattern in a real application, check its configuration against the application's framework version, hosting environment, and security requirements.

## Course map

### Foundations and ASP.NET Core basics: Chapters 001-016

Learn the web platform, HTTP foundations, setup, project structure, application startup, middleware, configuration, dependency injection, logging, routing, and static assets.

### HTTP, Razor, and MVC: Chapters 017-027

Work with requests and responses, binding and validation, forms, Razor, Razor Pages, MVC controllers, views, view models, tag helpers, filters, and conventions.

### APIs and outgoing HTTP: Chapters 028-038

Build and document APIs, handle errors, work with JSON, version and paginate routes, apply rate limits, and call external services.

### Data access and application structure: Chapters 039-047

Choose a data approach, set up EF Core, model entities and relationships, apply migrations, perform CRUD operations, query with LINQ, handle transactions, and organize application services.

### Identity, security, and caching: Chapters 048-059

Add users and permissions, protect APIs and forms, manage secrets, configure HTTPS and CORS, handle files safely, and use sessions and caching.

### Real-time, Blazor, localization, and accessibility: Chapters 060-065

Build real-time features, create Blazor apps and components, validate forms, understand rendering modes, and improve localization and accessibility.

### Testing, monitoring, and deployment: Chapters 066-074

Write unit and integration tests, add health checks and structured observability, improve performance, publish applications, configure hosting and containers, and plan CI/CD.

### Projects and review: Chapters 075-079

Build complete projects, check understanding with solved review questions, use the glossary, and follow the study plan.

## Full chapter index

### Foundations and ASP.NET Core basics

- [Follow the ASP.NET Core Learning Roadmap](chapters/001-follow-the-aspnet-core-learning-roadmap.md)
- [Understand ASP.NET and ASP.NET Core](chapters/002-understand-aspnet-and-aspnet-core.md)
- [Explore the .NET Web Platform](chapters/003-explore-the-dotnet-web-platform.md)
- [Learn Web and HTTP Foundations](chapters/004-learn-web-and-http-foundations.md)
- [Prepare C# and .NET Prerequisites](chapters/005-prepare-csharp-and-dotnet-prerequisites.md)
- [Install the .NET SDK and Development Tools](chapters/006-install-the-dotnet-sdk-and-development-tools.md)
- [Create and Run Your First ASP.NET Core App](chapters/007-create-and-run-your-first-aspnet-core-app.md)
- [Explore Project Files and Folder Structure](chapters/008-explore-project-files-and-folder-structure.md)
- [Use the .NET CLI for Build and Run Workflows](chapters/009-use-the-dotnet-cli-for-build-and-run-workflows.md)
- [Understand Program.cs and the Application Host](chapters/010-understand-programcs-and-the-application-host.md)
- [Build the Request Pipeline with Middleware](chapters/011-build-the-request-pipeline-with-middleware.md)
- [Configure Environments and Application Settings](chapters/012-configure-environments-and-application-settings.md)
- [Use Dependency Injection and Service Lifetimes](chapters/013-use-dependency-injection-and-service-lifetimes.md)
- [Add Logging and Diagnostics](chapters/014-add-logging-and-diagnostics.md)
- [Route Requests to Endpoints](chapters/015-route-requests-to-endpoints.md)
- [Serve Static Files and Web Assets](chapters/016-serve-static-files-and-web-assets.md)

### HTTP, Razor, and MVC

- [Understand HTTP Requests, Responses, and Status Codes](chapters/017-understand-http-requests-responses-and-status-codes.md)
- [Bind and Validate Request Models](chapters/018-bind-and-validate-request-models.md)
- [Process HTML Forms and User Input](chapters/019-process-html-forms-and-user-input.md)
- [Write, Render, and Reuse Razor Syntax](chapters/020-write-renders-and-reuse-razor-syntax.md)
- [Build Pages with Razor Pages](chapters/021-build-pages-with-razor-pages.md)
- [Understand the Model View Controller Pattern](chapters/022-understand-the-model-view-controller-pattern.md)
- [Create MVC Controllers and Actions](chapters/023-create-mvc-controllers-and-actions.md)
- [Build Views, Layouts, and Partial Views](chapters/024-build-views-layouts-and-partial-views.md)
- [Create View Models and Pass Data to Views](chapters/025-create-view-models-and-pass-data-to-views.md)
- [Transform HTML with Tag Helpers](chapters/026-transform-html-with-tag-helpers.md)
- [Apply MVC Filters and Conventions](chapters/027-apply-mvc-filters-and-conventions.md)

### APIs and outgoing HTTP

- [Handle Errors and Return Problem Details](chapters/028-handle-errors-and-return-problem-details.md)
- [Design HTTP APIs and Resource Routes](chapters/029-design-http-apis-and-resource-routes.md)
- [Build APIs with Minimal APIs](chapters/030-build-apis-with-minimal-apis.md)
- [Build Controller-Based Web APIs](chapters/031-build-controller-based-web-apis.md)
- [Return JSON and Control Serialization](chapters/032-return-json-and-control-serialization.md)
- [Validate API Input and Format Errors](chapters/033-validate-api-input-and-format-errors.md)
- [Document APIs with OpenAPI](chapters/034-document-apis-with-openapi.md)
- [Add API Versioning and Compatible Changes](chapters/035-add-api-versioning-and-compatible-changes.md)
- [Implement Pagination, Filtering, and Sorting](chapters/036-implement-pagination-filtering-and-sorting.md)
- [Apply Rate Limiting to Web APIs](chapters/037-apply-rate-limiting-to-web-apis.md)
- [Call External Services with HttpClient](chapters/038-call-external-services-with-httpclient.md)

### Data access and application structure

- [Choose a Data Access Approach](chapters/039-choose-a-data-access-approach.md)
- [Set Up Entity Framework Core](chapters/040-set-up-entity-framework-core.md)
- [Model Entities and Configure a DbContext](chapters/041-model-entities-and-configure-a-dbcontext.md)
- [Create and Apply Database Migrations](chapters/042-create-and-apply-database-migrations.md)
- [Perform Create, Read, Update, and Delete Operations](chapters/043-perform-create-read-update-and-delete-operations.md)
- [Model Relationships and Navigation Properties](chapters/044-model-relationships-and-navigation-properties.md)
- [Query Data with LINQ and Entity Framework](chapters/045-query-data-with-linq-and-entity-framework.md)
- [Manage Transactions and Concurrent Updates](chapters/046-manage-transactions-and-concurrent-updates.md)
- [Organize Services and Application Layers](chapters/047-organize-services-and-application-layers.md)

### Identity, security, and caching

- [Understand Authentication and Authorization](chapters/048-understand-authentication-and-authorization.md)
- [Add User Accounts with ASP.NET Core Identity](chapters/049-add-user-accounts-with-aspnet-core-identity.md)
- [Configure Cookie Authentication](chapters/050-configure-cookie-authentication.md)
- [Authorize with Roles and Policies](chapters/051-authorize-with-roles-and-policies.md)
- [Protect APIs with Bearer Tokens](chapters/052-protect-apis-with-bearer-tokens.md)
- [Secure Configuration, Secrets, and Data Protection](chapters/053-secure-configuration-secrets-and-data-protection.md)
- [Use HTTPS and Security Headers](chapters/054-use-https-and-security-headers.md)
- [Configure Cross-Origin Resource Sharing](chapters/055-configure-cross-origin-resource-sharing.md)
- [Prevent Cross-Site Request Forgery and Cross-Site Scripting](chapters/056-prevent-cross-site-request-forgery-and-xss.md)
- [Handle File Uploads and Downloads Safely](chapters/057-handle-file-uploads-and-downloads-safely.md)
- [Use Session State and Distributed Caching](chapters/058-use-session-state-and-distributed-caching.md)
- [Cache Responses and Application Data](chapters/059-cache-responses-and-application-data.md)

### Real-time, Blazor, localization, and accessibility

- [Build Real-Time Features with SignalR](chapters/060-build-real-time-features-with-signalr.md)
- [Build Interactive Apps with Blazor](chapters/061-build-interactive-apps-with-blazor.md)
- [Create Blazor Components and Pass Parameters](chapters/062-create-blazor-components-and-pass-parameters.md)
- [Build Blazor Forms and Validation](chapters/063-build-blazor-forms-and-validation.md)
- [Understand Blazor Rendering and Interactivity](chapters/064-understand-blazor-rendering-and-interactivity.md)
- [Localize Applications and Support Accessibility](chapters/065-localize-applications-and-support-accessibility.md)

### Testing, monitoring, and deployment

- [Write Unit Tests for ASP.NET Core Apps](chapters/066-write-unit-tests-for-aspnet-core-apps.md)
- [Test HTTP Endpoints and Data Access](chapters/067-test-http-endpoints-and-data-access.md)
- [Add Health Checks and Structured Logging](chapters/068-add-health-checks-and-structured-logging.md)
- [Monitor Traces, Metrics, and Application Errors](chapters/069-monitor-traces-metrics-and-application-errors.md)
- [Improve Application Performance](chapters/070-improve-application-performance.md)
- [Publish Framework-Dependent and Self-Contained Apps](chapters/071-publish-framework-dependent-and-self-contained-apps.md)
- [Host Apps Behind a Reverse Proxy or IIS](chapters/072-host-applications-behind-a-reverse-proxy-or-iis.md)
- [Containerize and Deploy an ASP.NET Core App](chapters/073-containerize-and-deploy-an-aspnet-core-app.md)
- [Configure CI/CD and Environment-Specific Deployment](chapters/074-configure-ci-cd-and-environment-specific-deployment.md)

### Projects and review

- [Build a Task Tracker with MVC and Entity Framework](chapters/075-build-a-task-tracker-with-mvc-and-entity-framework.md)
- [Build a Secure JSON API Project](chapters/076-build-a-secure-json-web-api-project.md)
- [Review with Exercises, Quiz, and Coding Challenges](chapters/077-review-with-exercises-quiz-and-coding-challenges.md)
- [Use the ASP.NET Core Glossary](chapters/078-use-the-aspnet-core-glossary.md)
- [Follow the Syllabus and Study Plan](chapters/079-follow-the-syllabus-and-study-plan.md)

## Practice projects

The course includes two guided projects:

- [Build a Task Tracker with MVC and Entity Framework](chapters/075-build-a-task-tracker-with-mvc-and-entity-framework.md)
- [Build a Secure JSON API Project](chapters/076-build-a-secure-json-web-api-project.md)

## License

These notes are distributed under the MIT License. See [LICENSE](LICENSE) for the license terms.
