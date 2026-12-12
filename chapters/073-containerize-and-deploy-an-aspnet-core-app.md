# Chapter 073 - Containerize and Deploy an ASP.NET Core App

A container image packages an application and the files it needs to run. Containers help make development, testing, and deployment environments more consistent. They do not remove the need to configure secrets, networking, storage, and monitoring.

## Use a multi-stage Dockerfile

The build stage needs the SDK. The runtime stage needs only the ASP.NET Core runtime and published app. This keeps build tools out of the final image.

Assume the project file is named `AspNetCourse.csproj` and is in the same folder as the Dockerfile:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY AspNetCourse.csproj ./
RUN dotnet restore AspNetCourse.csproj
COPY . ./
RUN dotnet publish AspNetCourse.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=build /app/publish ./
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "AspNetCourse.dll"]
```

Replace the project and assembly names with the real names in your app. Keep a `.dockerignore` file so local build output, secrets, and version-control metadata are not copied into the build context.

## Build and run locally

```powershell
docker build -t aspnet-course:local .
docker run --rm -p 8080:8080 --name aspnet-course aspnet-course:local
```

Open the local app on the mapped port. The host port on the left can differ, for example `5000:8080`, while the container continues to listen on port 8080.

## Configure the container safely

Pass environment-specific configuration at runtime. Do not bake production credentials into `ENV`, source code, image layers, or build arguments. Use the hosting platform's secret mechanism and restrict who can read it.

Run as a non-root user when the image supports it. Grant write access only to directories that genuinely need it. Keep the container filesystem read-only when the app design permits it, and use an explicit persistent volume for data that must survive container replacement.

## Understand container lifecycle

A container can stop and be replaced. Do not store important user data only in its writable layer. Keep durable data in a database or persistent storage service. On shutdown, stop accepting new work and allow in-flight requests a reasonable period to finish.

A health endpoint can tell a container platform whether the app is responding. A process check alone does not prove that required dependencies work. Keep public health responses minimal. If a container health command needs a utility such as `curl`, install it intentionally or use a platform-native probe, because minimal runtime images may not include diagnostic utilities.

## Deploy an image

A typical flow is:

1. Build the image from a reviewed source revision.
2. Run automated tests and security checks.
3. Tag the image with an immutable revision identifier.
4. Push it to a private or approved image registry.
5. Deploy that exact tag to a test environment.
6. Verify health, logs, configuration, and key user flows.
7. Promote the same image to production after approval.

Avoid relying only on a moving tag such as `latest`. Pinning a version or digest makes it clear which artifact was deployed and supports rollback.

## Exercises with answers

1. **Why use two Docker build stages?**
   **Answer:** The SDK is needed to compile, but the final runtime image can omit build tools and contain only published output.
2. **What should replace `AspNetCourse.dll` in the example?**
   **Answer:** The actual assembly name produced by the web project.
3. **Should a production password be written into the Dockerfile?**
   **Answer:** No. Provide it at runtime through a protected secret mechanism.
4. **Where should uploaded files that must survive redeployment live?**
   **Answer:** In a database or persistent storage service mounted or connected intentionally, not only in the container's writable layer.
5. **Why use an immutable image tag?**
   **Answer:** It identifies the exact built artifact and makes promotion and rollback more reliable.

## Solved coding challenge

**Challenge:** Build and run the app locally with a host port of 5000 mapped to container port 8080.

```powershell
docker build -t aspnet-course:dev .
docker run --rm -p 5000:8080 `
  -e ASPNETCORE_HTTP_PORTS=8080 `
  --name aspnet-course-dev aspnet-course:dev
```

**Solution notes:** The app listens on port 8080 inside the container and the host exposes it on port 5000. The container is removed after it stops. For deployment, supply secrets through the platform and use a versioned image tag instead of the development tag.

## Chapter recap

- Build with the SDK image and run with a smaller runtime image.
- Exclude local artifacts and secrets from the build context.
- Run as a non-root user and provide secrets at runtime.
- Store durable data outside the container's writable layer.
- Test and promote an immutable image through environments.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
