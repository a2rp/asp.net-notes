# Chapter 003 - Explore the .NET Web Platform

## What happens when you build an ASP.NET Core application?

An ASP.NET Core project uses several pieces of the .NET platform. Understanding the pieces helps explain why a project can build on one machine but fail on another.

- **C# source files** contain the application code you write.
- **The project file** describes the project, target framework, settings, and package references.
- **The .NET SDK** restores packages, compiles code, runs tests, and publishes output.
- **The .NET runtime** executes the compiled application.
- **ASP.NET Core libraries** provide web features such as HTTP routing and middleware.
- **A web server** accepts HTTP connections and passes requests to the ASP.NET Core app. Kestrel is the built-in cross-platform server.
- **NuGet packages** add reusable libraries to a project.

These parts work together. A simplified flow is:

~~~text
C# source + project file
          |
          v
       .NET SDK
          |
          v
compiled application + dependencies
          |
          v
 .NET runtime + ASP.NET Core
          |
          v
 web server handles HTTP requests
~~~

## SDK and runtime are not the same

The SDK includes development commands. For example:

~~~text
dotnet new web -o PlatformDemo
cd PlatformDemo
dotnet build
dotnet run
~~~

`dotnet new` creates a project, `dotnet build` compiles it, and `dotnet run` builds if needed and starts it. The runtime is needed to execute the application. A deployment can either rely on a compatible runtime already installed or include a runtime as part of a self-contained published output. Deployment details come later.

Inspect the installed platform with:

~~~text
dotnet --info
dotnet --list-sdks
dotnet --list-runtimes
~~~

A machine can have a runtime without the SDK. That machine may run an application but cannot necessarily build it. A developer machine commonly needs the SDK.

## Read the project file

A web project file ends in `.csproj`. A simple project might look like this:

~~~xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
~~~

The target framework shown is an example. Use a target that is installed and supported for your environment. Do not copy a framework version blindly from another project.

`Microsoft.NET.Sdk.Web` selects web-project build behavior. `TargetFramework` determines which .NET APIs the project can use. Nullable reference checking can help find code paths where a reference may be missing. Implicit usings reduce repeated namespace declarations in beginner projects.

A package reference can be added like this:

~~~xml
<ItemGroup>
  <PackageReference Include="Some.Library" Version="1.2.3" />
</ItemGroup>
~~~

This is only a shape example. A real package must exist, be compatible with the target framework, and be selected at a deliberate version. The package restore step downloads dependencies into the local package cache.

## Build output and dependencies

When the SDK builds a project, it checks the project and dependencies, compiles C# source, and places output under a build directory such as `bin`. The `obj` directory contains intermediate generated files used during build.

~~~text
dotnet restore
dotnet build --configuration Debug
dotnet build --configuration Release
~~~

Restore resolves packages. A normal build usually restores automatically when needed. Debug builds are convenient during development. Release builds are optimized for publishing, but a Release build alone is not a deployment package.

Do not edit generated files in `bin` or `obj`. Change source code, project settings, or package references, then build again.

## ASP.NET Core and the server

Kestrel is the web server commonly used by ASP.NET Core applications. During local development, the app can listen directly on a local address. In production, it may run behind a reverse proxy or platform host. The proxy and app have separate responsibilities: the proxy may accept public connections and forward requests to the application process.

The application host brings together services, logging, configuration, and the server lifecycle. In modern project templates, `WebApplication.CreateBuilder` prepares a builder and `builder.Build()` creates the app.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "The web server reached the app.");

app.Run();
~~~

The server accepts the request. The endpoint then creates a response. The host keeps the application running until it is stopped.

## Framework references and packages

A web SDK project typically receives the ASP.NET Core shared framework through the SDK's standard web project configuration. Some features are available as part of that framework. Other features may require an additional NuGet package.

Before adding a package, ask:

1. Does the target framework already provide this API?
2. Is the package maintained and compatible with the project's target?
3. Does the package introduce transitive dependencies or configuration?
4. Is this package needed, or can a small built-in feature solve the task?

Every direct package adds another dependency to update and understand. Keep package choices intentional.

## A small troubleshooting guide

- **`dotnet` is not recognized:** The SDK may not be installed or the current terminal may not have refreshed its environment.
- **No compatible framework found:** The target framework and installed SDK/runtime do not match the project's needs.
- **Package restore fails:** Check the package name, version, network access, and target framework compatibility.
- **Build succeeds but the app does not start:** Check startup exceptions, runtime availability, configuration, and the terminal's error message.
- **A port is already in use:** Another process may be listening on that address. Stop the other process or configure a different local address.

Read the complete error before changing settings. The first error in the output is often more useful than the later messages that report consequences.

## Exercises with answers

### 1. What does the SDK do that the runtime does not?

**Answer:** The SDK provides development tools for creating, restoring, building, testing, and publishing projects. The runtime executes applications.

### 2. Can a computer run a .NET app without having the SDK?

**Answer:** Yes, if it has the compatible runtime required by that app, or the app is deployed with its runtime as a self-contained application.

### 3. Which file declares a project's target framework and package references?

**Answer:** The `.csproj` project file.

### 4. What does Kestrel do?

**Answer:** It is the built-in cross-platform web server used to accept HTTP connections for ASP.NET Core applications.

### 5. Should you manually edit files under `bin` after a build?

**Answer:** No. They are generated outputs. Edit source or project configuration and rebuild.

### 6. Does `dotnet build -c Release` by itself publish an application to a hosting server?

**Answer:** No. It creates a Release build. Publishing and deployment are separate steps.

### 7. Why should package versions be chosen deliberately?

**Answer:** Packages have compatibility, maintenance, and dependency effects. A deliberate version helps the project build consistently and limits unnecessary dependencies.

## Coding challenge: Add a platform status endpoint

Create a minimal app that returns a small JSON response describing the application name and whether the app is running in development. Do not expose machine paths or secret configuration values.

### Solution

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/status", (IWebHostEnvironment environment) =>
    Results.Ok(new
    {
        Application = "PlatformDemo",
        DevelopmentMode = environment.IsDevelopment()
    }));

app.Run();
~~~

The environment service is provided by the ASP.NET Core host. The response contains only a simple name and a boolean. A production health endpoint often returns a carefully designed status and should not reveal internal paths, connection strings, or secrets.

## Chapter recap

- The SDK builds projects; the runtime runs applications.
- The project file selects a target framework and package dependencies.
- Kestrel accepts HTTP requests for ASP.NET Core applications.
- Build output is generated and should not be edited by hand.
- Diagnose SDK, runtime, dependency, configuration, and port errors separately.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
