# Chapter 074 - Configure CI/CD and Environment-Specific Deployment

Continuous integration (CI) checks changes automatically. Continuous delivery or deployment (CD) moves a verified build toward a release. The purpose is to make the build repeatable, catch problems early, and deploy a known artifact consistently.

## A simple pipeline shape

A useful pipeline separates verification from deployment:

```text
restore -> build -> test -> security checks -> publish artifact -> deploy to test -> verify -> approve -> deploy to production
```

The pipeline should stop when a required check fails. A deployment must use the artifact that passed the checks instead of rebuilding different code later.

## Run repeatable checks

A basic command sequence for an ASP.NET Core solution might look like this:

```powershell
dotnet restore CourseStore.sln
dotnet build CourseStore.sln -c Release --no-restore
dotnet test CourseStore.sln -c Release --no-build
dotnet publish src\CourseStore\CourseStore.csproj -c Release -o artifacts\publish
```

Use the actual solution and project paths from your repository. Keep test data independent from production data. If integration tests require a database, provision a temporary test database and clean it up when the job finishes.

## Keep environments separate

Common environments include development, test or staging, and production. They can run the same artifact with different configuration:

- Different database connection strings.
- Different logging levels and telemetry destinations.
- Different external service credentials.
- Production-only security policies and hostnames.

The application should read configuration at startup or through its configured providers. Never commit environment secrets to the repository. Store them in the CI platform's protected secret store and grant access only to the jobs and people that need them.

## Use deployment gates

A production job can require an approval or a successful staging verification. Checks should include:

- The service starts and passes its health checks.
- A small set of high-value user flows works.
- Database migrations are planned and compatible with the deployed code.
- Logs and dashboards show no unexpected increase in errors.
- The rollback procedure is known and tested.

A pipeline passing is evidence that automated checks passed. It is not proof that every production condition was tested.

## Handle database changes carefully

A code rollback does not automatically reverse a database migration. Prefer a staged change that is compatible with both the old and new application versions:

1. Add a new nullable field or table.
2. Deploy code that can work with both old and new schema forms.
3. Backfill data if needed.
4. Switch reads and writes to the new shape.
5. Remove obsolete schema only after the old version is no longer used.

For small projects, a controlled migration during deployment may be acceptable. For larger systems, use an explicit migration job with limited database permissions and an operational review.

## Publish and promote one artifact

Give each artifact a unique revision or build number. Store its checksum or provenance when the platform supports it. Deploy the same artifact to staging and production so the tested output is exactly what users receive.

Do not use a mutable label alone to identify a production release. Keep enough release history to identify what is running and to roll back quickly.

## Example deployment policy

```text
On every change:
  restore, build, test, and run static checks

On changes merged to the release branch:
  publish an immutable artifact
  deploy it to staging
  run smoke tests

Before production:
  require an authorized approval
  confirm database compatibility and rollback plan

After production:
  verify health and key flows
  watch errors and latency
```

This is a policy sketch, not a CI provider's exact syntax. Translate each step into the platform used by your team.

## Exercises with answers

1. **Why should production deploy the same artifact tested in staging?**
   **Answer:** Rebuilding can produce a different output, so promoting the tested artifact reduces differences between verification and release.
2. **Where should a deployment password be stored?**
   **Answer:** In the CI or hosting platform's protected secret store, with limited access.
3. **Does a successful unit test prove a production deployment is healthy?**
   **Answer:** No. Startup configuration, external dependencies, infrastructure, and real deployment behavior still need checks.
4. **Why is database rollback different from application rollback?**
   **Answer:** A schema or data change may not be safely reversible just by deploying older code.
5. **Name two post-deployment checks.**
   **Answer:** Check the health endpoint and verify an important user flow, then monitor errors and latency.

## Solved coding challenge

**Challenge:** Write a deployment sequence that refuses to promote when tests fail and reuses one artifact.

```text
restore dependencies
build Release output
run unit and integration tests
if any required check fails:
  stop the pipeline
publish artifact with revision 4f29c1a
deploy artifact 4f29c1a to staging
run health and smoke checks
if checks pass and approval is recorded:
  deploy artifact 4f29c1a to production
verify health and monitor logs
```

**Why this is a solution:** A failed check halts the sequence. The staging and production environments receive the same immutable artifact. Approval, smoke testing, and post-release observation provide clear control points.

## Chapter recap

- Use repeatable restore, build, test, and publish steps.
- Keep environment configuration outside source control.
- Protect secrets and limit deployment permissions.
- Test one artifact in staging, then promote that same artifact.
- Plan schema changes and rollback separately from application code.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
