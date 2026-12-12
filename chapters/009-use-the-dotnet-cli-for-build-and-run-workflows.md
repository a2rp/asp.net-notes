# Chapter 009 - Use the .NET CLI for Build and Run Workflows

## What is the .NET CLI?

The .NET command-line interface lets you create, restore, build, run, test, and publish projects from a terminal. Knowing the commands makes your work repeatable and helps when an IDE is not available.

Run commands from the project folder unless a command includes an explicit project path.

## Create projects

List templates:

~~~text
dotnet new list
~~~

Create a small web project:

~~~text
dotnet new web -o CliDemo
cd CliDemo
~~~

Create a server-rendered web application in a different folder:

~~~text
dotnet new webapp -o PagesDemo
~~~

Create an API project:

~~~text
dotnet new webapi -o CatalogApi
~~~

Template output can vary by SDK version and options. After creation, inspect `Program.cs` and the project file to understand what the template generated.

## Restore and build

~~~text
dotnet restore
dotnet build
dotnet build --configuration Release
~~~

Restore resolves the project's package dependencies. Build compiles the application and reports errors. A normal `dotnet build` performs restore when required, so you do not always need to run the commands separately.

Build a specific project from another folder:

~~~text
dotnet build .\src\CatalogApi\CatalogApi.csproj
~~~

On a different operating system, use that shell's path separators or a path accepted by the CLI.

## Run and watch

~~~text
dotnet run
~~~

The command builds and starts the application. The terminal prints the listening address. Keep the process active while making requests.

For supported project templates, the watch command rebuilds or reloads as files change:

~~~text
dotnet watch run
~~~

Watch is a development convenience. It is not a production hosting mechanism.

## Test and clean

Run the tests in the solution or project:

~~~text
dotnet test
~~~

A project without a test project may report that there are no tests. Later chapters create meaningful unit and integration tests.

Remove generated build output:

~~~text
dotnet clean
~~~

Clean does not delete your source code. It removes build outputs so the next build starts without those generated artifacts.

## Work with packages

List packages referenced by a project:

~~~text
dotnet list package
~~~

Add a package when it is needed and compatible with the target framework:

~~~text
dotnet add package Some.Package
~~~

The package name above is a placeholder, not an instruction to install an arbitrary library. Review the selected dependency and its version before adding it.

## Publish an app

Publish output for deployment:

~~~text
dotnet publish --configuration Release
~~~

Publishing creates deployment output. The exact files and runtime requirements depend on the project and publish settings. Publishing is not the same as deploying to a server; the output still needs to be hosted and configured.

## Understand exit codes

Most CLI commands return an exit code. A successful command usually returns 0. Build automation uses a nonzero exit code to detect failures. When a command fails:

1. Read the first meaningful error message.
2. Check the command's current directory and project path.
3. Confirm the target framework and selected SDK.
4. Check whether restore or build failed.
5. Repeat the smallest command that reproduces the problem.

Do not run publish or deployment commands against a production target until you understand what they will change.

## Example: build a repeatable local workflow

A simple sequence for a project is:

~~~text
dotnet restore
dotnet build
dotnet test
dotnet run
~~~

Each command has a distinct role. Restore prepares dependencies, build compiles, test runs automated checks, and run starts the application. In everyday development, build and run can restore automatically, but separating the steps can make errors easier to locate.

## Exercises with answers

### 1. Which command creates a new web project?

**Answer:** `dotnet new web -o ProjectName` creates a minimal web project in a folder named `ProjectName`.

### 2. What does `dotnet build` check?

**Answer:** It restores dependencies when needed and compiles the project. It does not prove that every runtime behavior is correct.

### 3. What does `dotnet test` do?

**Answer:** It builds and runs the test projects it finds in the solution or project.

### 4. Is `dotnet watch run` appropriate for production hosting?

**Answer:** No. It is a development workflow that watches files and runs the app while you edit.

### 5. Does publishing automatically deploy the application to a server?

**Answer:** No. Publishing prepares output. A deployment process must copy or deliver that output to a hosting environment and configure it.

### 6. Why might `dotnet build` select an unexpected SDK?

**Answer:** A `global.json` file may request a version, or the current folder may be under a directory with SDK selection settings.

### 7. What does a nonzero command exit code usually indicate?

**Answer:** The command failed. Build scripts and automation use it to stop or report an unsuccessful step.

## Coding challenge: Create, build, test, and run a tiny service

Use CLI commands to create a web app named `CliChallenge`, add a GET route `/status` that returns a JSON state, build it, and run it.

### Solution

Create the project:

~~~text
dotnet new web -o CliChallenge
cd CliChallenge
~~~

Replace the contents of `Program.cs` with:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/status", () => Results.Ok(new
{
    State = "Ready",
    Source = "CliChallenge"
}));

app.Run();
~~~

Build and start it:

~~~text
dotnet build
dotnet run
~~~

Use the local address printed in the terminal and append `/status` to test the route. It should return a successful response with JSON values for `State` and `Source`. The project has no test project yet, so add automated tests in the testing chapters.

## Chapter recap

- Use `dotnet new` to create a project from an installed template.
- Use restore, build, test, run, watch, clean, and publish for different tasks.
- Read generated files and inspect template options instead of assuming all SDKs produce identical output.
- Publishing prepares files; hosting and deployment are separate concerns.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
