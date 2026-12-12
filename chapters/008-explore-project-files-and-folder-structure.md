# Chapter 008 - Explore Project Files and Folder Structure

## Why the project structure matters

An ASP.NET Core project contains source code, build settings, configuration, and sometimes web assets. Knowing what each file does helps you find the right place for a change and avoid editing generated output.

A small web project may look like this:

~~~text
FirstWebApp/
  FirstWebApp.csproj
  Program.cs
  appsettings.json
  appsettings.Development.json
  Properties/
    launchSettings.json
  wwwroot/
    css/
    js/
    images/
  bin/
  obj/
~~~

Templates differ. A project using MVC or Razor Pages may also contain `Controllers`, `Views`, or `Pages`. A project using Blazor may contain Razor component files and related folders.

## The important files

### Project file

`FirstWebApp.csproj` describes the project. It commonly declares a target framework, build settings, and package references.

~~~xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
~~~

The target shown is an example. Use the version your project and installed SDK support.

### Program.cs

`Program.cs` configures services and request handling, then starts the app. As the project grows, keep startup configuration readable and move feature behavior into well-named classes.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Home");

app.Run();
~~~

### appsettings files

`appsettings.json` can store ordinary configuration such as logging levels or feature settings. An environment-specific file, such as `appsettings.Development.json`, can override values for that environment.

Do not commit production passwords, private keys, tokens, or other secrets to a settings file. Configuration sources and secret handling are covered later.

### launchSettings.json

A local launch settings file can define developer launch profiles and local addresses for running the app. These settings are for local development tooling. They do not automatically configure a production server.

### wwwroot

`wwwroot` is the public web root for static assets such as CSS, JavaScript, and images. Anything served from this folder should be treated as publicly accessible. Do not store private uploads, credentials, or internal files there.

### bin and obj

The SDK creates `bin` and `obj` during builds. They contain generated outputs and intermediate files. Do not edit them by hand. They are normally excluded from version control.

## Separate source by responsibility

A small project can begin with a single `Program.cs`. As it grows, use folders to make responsibilities easier to find:

~~~text
TaskApp/
  Program.cs
  Controllers/
  Models/
  Services/
  Data/
  Views/
  wwwroot/
~~~

The exact folders depend on the application style. A Minimal API project may not need controllers or views. A Razor Pages project organizes page handlers under `Pages`. Avoid adding empty layers just to match a folder diagram.

A useful rule is to group code by purpose when it improves navigation, not to create a folder for every class automatically.

## Inspect files using the CLI

From the project folder:

~~~text
dotnet new list
dotnet build
dotnet run
~~~

Use your editor's file tree to inspect folders. If a generated file appears under `obj`, treat it as build output. If a source file is in the project folder and included by the SDK's default compile rules, the SDK usually picks it up automatically.

## Example: place a public image

If a logo should be served as a public image, a typical project location is:

~~~text
wwwroot/images/logo.svg
~~~

A static web asset is not the same as an uploaded private document. A profile photo uploaded by a user may need authorization and storage outside the public web root.

## Example: a small MVC project

An MVC project may group its code like this:

~~~text
Storefront/
  Controllers/
    ProductsController.cs
  Models/
    Product.cs
  Views/
    Products/
      Index.cshtml
  wwwroot/
    css/
      site.css
  Program.cs
  Storefront.csproj
~~~

The controller handles a request, the model represents data, and the view creates HTML. Later chapters explain how these files work together.

## Exercises with answers

### 1. Which file is the main startup file in a modern minimal app template?

**Answer:** `Program.cs`.

### 2. Where should a public CSS file normally go?

**Answer:** Under `wwwroot`, often in a subfolder such as `wwwroot/css`.

### 3. Should production passwords be committed in appsettings.json?

**Answer:** No. Keep secrets in an appropriate secret store or protected environment configuration, not in source control.

### 4. What are `bin` and `obj` for?

**Answer:** They contain build output and intermediate generated files produced by the SDK.

### 5. Do local launch profiles automatically define production hosting configuration?

**Answer:** No. Launch settings primarily support local development workflows and do not configure a production host by themselves.

### 6. Must every project have Controllers and Views folders?

**Answer:** No. The folders depend on the chosen app style. Minimal API apps may use neither, while MVC apps commonly use both.

### 7. Is wwwroot a safe location for private user uploads?

**Answer:** Usually not. Files served from the public web root can be publicly accessible. Private uploads need access control and appropriate storage.

## Coding challenge: Serve a static information file

Create a text file at `wwwroot/info.txt` containing a short public message. Configure the app to serve static files and request `/info.txt` from the local server.

### Solution

Create this file:

~~~text
wwwroot/info.txt
~~~

Its contents:

~~~text
This practice app serves a static information file.
~~~

Configure the pipeline before starting the app:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseStaticFiles();

app.MapGet("/", () => "Open the info file from the local app.");

app.Run();
~~~

The middleware maps the public web root to the site's URL space, so the file can be requested at `/info.txt`. Never place private configuration or user uploads in this public folder.

## Chapter recap

- The project file controls important build settings and dependencies.
- Program.cs configures the app's services and request pipeline.
- Configuration files and launch settings have different purposes.
- wwwroot contains public static assets, while bin and obj contain generated build files.
- Organize folders around real responsibilities and the selected app style.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
