# Chapter 006 - Install the .NET SDK and Development Tools

## What to install

To build ASP.NET Core applications, start with a .NET SDK that is compatible with the target framework you plan to use. The SDK includes the compiler and command-line tools. It also installs or uses compatible runtimes.

You can write code with an IDE or a text editor. A typical setup includes:

- A compatible .NET SDK.
- A terminal such as PowerShell, Command Prompt, or a shell on your operating system.
- An editor or IDE with C# support.
- Git for tracking changes.
- Optional container or database tools when a later project requires them.

Install from a trusted software distribution process available to your operating system or organization. Avoid mixing a random SDK installer with a project that requires a different target framework.

## Verify the installation

Open a new terminal after installing the SDK. A fresh terminal reloads environment variables such as the command search path.

~~~text
dotnet --version
dotnet --list-sdks
dotnet --list-runtimes
dotnet --info
~~~

- `dotnet --version` prints the SDK selected in the current directory.
- `dotnet --list-sdks` lists installed SDKs.
- `dotnet --list-runtimes` lists installed runtimes.
- `dotnet --info` reports more platform and installation details.

The SDK selected can be affected by a `global.json` file in the current directory or a parent directory. If the selected SDK is unexpected, inspect the project and parent folders before reinstalling anything.

## Check available project templates

~~~text
dotnet new list
~~~

This lists templates available in the installed SDK. Common ASP.NET Core templates include web, web application, MVC, API, and Blazor templates. A template may have different options across SDK versions, so check the command's help when a flag is unfamiliar:

~~~text
dotnet new web --help
dotnet new webapi --help
~~~

## Create a first project

Create an empty web project in a new folder:

~~~text
dotnet new web -o SetupDemo
cd SetupDemo
dotnet run
~~~

The terminal displays the local address or addresses where the development server is listening. Use the address printed by your running app. Press `Ctrl+C` in that terminal to stop it.

You can build without starting the server:

~~~text
dotnet build
~~~

A successful build confirms that the current source compiles with the selected SDK and restored dependencies. It does not prove that every route or database operation works. Those behaviors need tests or manual checks.

## Choose an editor workflow

The command line and IDE are complementary:

- Use the terminal to run commands the same way an automated build can run them.
- Use the editor for navigation, refactoring, completion, and debugging.
- Keep project configuration in files so another developer can reproduce the setup.

An IDE can create projects through menus, but knowing the equivalent CLI commands makes it easier to diagnose and automate builds.

## Common installation problems

### The terminal cannot find `dotnet`

The SDK may not be installed, or the installation directory may not be on the command search path. Open a new terminal and check again. If it still fails, repair the installation using your approved software installation process.

### The wrong SDK is selected

A `global.json` file may request an SDK version that is not installed. Read the error, locate the file, and decide whether to install that SDK or update the project's version policy.

### The project targets a missing framework

The project may require an SDK or runtime you do not have. Check its `.csproj` and installed SDKs. Do not change the target framework just to hide an error without understanding compatibility consequences.

### The app builds but will not start

A runtime, configuration value, certificate, or port could be missing. Read the full startup error and distinguish build errors from runtime errors.

## Exercises with answers

### 1. What does the .NET SDK provide?

**Answer:** It provides development tools for creating, restoring, building, testing, and publishing .NET projects.

### 2. What command lists installed SDKs?

**Answer:** `dotnet --list-sdks`.

### 3. What command lists available project templates?

**Answer:** `dotnet new list`.

### 4. Why open a new terminal after installing the SDK?

**Answer:** A new terminal reloads environment variables so it can see newly installed command paths.

### 5. Does a successful build prove that a web endpoint returns the correct response?

**Answer:** No. A build verifies compilation. Endpoint behavior must be exercised through tests or requests.

### 6. What should you inspect when a project selects a surprising SDK version?

**Answer:** Check for `global.json` in the current folder or a parent folder, as well as the project's target framework.

## Coding challenge: Add a development-only setup endpoint

Create a web app with a normal root response. Add `/dev/info` only when the app runs in the Development environment. Return the application name and runtime version, but do not return file paths or configuration values.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Setup is working.");

if (app.Environment.IsDevelopment())
{
    app.MapGet("/dev/info", () => Results.Ok(new
    {
        Application = "SetupDemo",
        Runtime = Environment.Version.ToString()
    }));
}

app.Run();
~~~

The development endpoint is not mapped in other environments. This reduces accidental disclosure. A runtime version alone is not a complete compatibility report, and this endpoint should not replace deployment checks.

## Chapter recap

- Install an SDK compatible with the chosen project target.
- Verify the SDK, runtimes, and templates from a fresh terminal.
- Use CLI commands alongside an IDE.
- Separate build failures from startup and runtime failures.
- Keep development-only diagnostic endpoints out of production.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
