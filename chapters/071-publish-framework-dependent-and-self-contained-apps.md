# Chapter 071 - Publish Framework-Dependent and Self-Contained Apps

A project runs on a developer machine because that machine has source code, SDK tools, and runtimes. Publishing creates deployment files that can run outside the development environment.

## Build and publish

Run publishing from the folder containing the web project file:

```powershell
dotnet restore
dotnet build -c Release
dotnet test -c Release
dotnet publish -c Release -o .\publish
```

`publish` contains the output intended for deployment. A Release build is optimized for deployment and testing. Do not copy the development `bin` folder as the deployment artifact.

## Framework-dependent publishing

A framework-dependent deployment contains the application and its dependencies. The target machine must have a compatible .NET runtime installed.

```powershell
dotnet publish -c Release --self-contained false -o .\publish-framework-dependent
```

This mode is usually smaller. The hosting environment manages the runtime installation and security updates. Confirm the required runtime is installed before launching the app.

## Self-contained publishing

A self-contained deployment includes the .NET runtime needed by the application. It targets a particular operating system and processor architecture, so the output is larger and should be built for the actual deployment environment.

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -o .\publish-win-x64
```

For a Linux x64 environment, use its matching runtime identifier instead of `win-x64`. Do not build for Windows and expect the result to run as a native Linux application.

Self-contained does not mean that every operating-system dependency is bundled. Review the target machine requirements and test on an environment that matches production.

## Single-file output

A single-file option can bundle app files into one executable for supported scenarios. It is still platform-specific and does not remove the need to test configuration, native dependencies, certificates, and external files.

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -o .\publish-single-file
```

A single file is a packaging choice, not automatically a faster or more secure application.

## Trimming and ahead-of-time options

Trimming removes code that appears unused. Reflection, dynamically loaded assemblies, serializers, and plugin systems can make code look unused even when it is required. Enable trimming only after reviewing warnings and exercising important features in the published output.

Native ahead-of-time compilation can improve startup or reduce runtime requirements for compatible applications, but it changes build requirements and has compatibility tradeoffs. Treat it as an optional optimization, measure it, and test the exact production workload.

## Use configuration outside the artifact

Keep environment-specific settings outside the published files. Supply connection strings, service endpoints, and credentials through deployment environment variables or a managed secret store. Never commit real passwords or production keys to a publish profile.

Set the environment deliberately. Production should use production error handling and should not expose development exception pages.

## Verify the artifact

1. Publish from a clean checkout or repeatable build environment.
2. Inspect the output folder for expected app files.
3. Configure environment variables in a test environment.
4. Start the published app, not the IDE-hosted version.
5. Check health endpoints, core user flows, logs, and outbound connections.
6. Verify the target operating system and runtime requirements.

A successful build does not prove that deployment configuration is correct.

## Exercises with answers

1. **What must be present on the server for framework-dependent output?**
   **Answer:** A compatible .NET runtime, along with the application's published files.
2. **Why does self-contained output need a target runtime identifier?**
   **Answer:** It includes runtime files for a particular operating system and architecture.
3. **Does a single-file deployment work identically on every operating system?**
   **Answer:** No. It is platform-specific and must be built and tested for each target.
4. **Why should trimming warnings be reviewed?**
   **Answer:** Reflection or dynamic loading can require code that the trimmer cannot infer is used.
5. **Where should a production database password be stored?**
   **Answer:** In deployment configuration or a managed secret store, not in source code or the published artifact.

## Solved coding challenge

**Challenge:** Publish a framework-dependent Release build into a named output folder and give a teammate a verification checklist.

```powershell
dotnet restore
dotnet test -c Release
dotnet publish -c Release --self-contained false -o .\artifacts\course-store
```

Checklist:

- Confirm the target host has a compatible .NET runtime.
- Configure the database connection securely outside the artifact.
- Start the published app in a staging environment.
- Verify the health endpoint and a read-only course request.
- Confirm logs contain no secrets and production errors do not expose stack traces.

**Why this is a solution:** The output is built in Release mode, tests run before publication, and the framework-dependent runtime requirement is explicit. The checklist validates the artifact in the way it will actually be hosted.

## Chapter recap

- `dotnet publish` produces deployment output.
- Framework-dependent output needs a compatible installed runtime.
- Self-contained output includes the runtime and is platform-specific.
- Single-file, trimming, and ahead-of-time options have tradeoffs.
- Keep secrets outside the artifact and test the published application.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
