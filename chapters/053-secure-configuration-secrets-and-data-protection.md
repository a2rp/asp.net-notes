# Chapter 053 - Secure Configuration, Secrets, and Data Protection

ASP.NET Core loads configuration from sources such as JSON files, environment variables, and secret providers. A secret is sensitive data such as a database password, signing key, API credential, or private certificate. Do not commit production secrets or embed them in source code.

Data Protection is a framework system that protects data such as authentication cookies, antiforgery tokens, and other protected payloads. It uses a key ring. It is separate from application configuration and does not automatically encrypt every value stored in a database.

## Understand configuration sources

A typical app reads configuration through `IConfiguration`:

~~~csharp
var connectionString = builder.Configuration.GetConnectionString("School")
    ?? throw new InvalidOperationException("School connection string is missing.");
~~~

Configuration can be overridden by later providers. Environment variables commonly override JSON settings. Hierarchical keys use double underscores in environment variable names, such as `ConnectionStrings__School`.

Keep ordinary defaults in `appsettings.json`, environment-specific non-secret values in environment files, and sensitive values in an appropriate secret store or protected deployment configuration. Review the configuration provider order so you know which source wins.

## Store development secrets outside the repository

The .NET Secret Manager tool helps keep local development values outside the project tree:

~~~powershell
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:School" "Data Source=school.db"
dotnet user-secrets list
~~~

Secret Manager is for development convenience. It does not encrypt secrets and is not a production vault. Never use production credentials for local testing. Remove or rotate secrets if they are accidentally committed.

In deployment, provide secrets through a managed secret store or a protected mechanism appropriate to the hosting platform. Environment variables can be convenient, but they may be visible to processes or operators with access to the machine. Limit access and avoid printing them in diagnostics.

## Protect secrets and configuration files

- Keep production credentials out of source control and build artifacts.
- Grant each application only the access it needs.
- Rotate credentials and remove unused secrets.
- Do not log configuration objects or connection strings.
- Separate development, test, and production credentials.
- Use secret scanning and repository access controls as additional safeguards.

If a secret is exposed, deleting the line in a later commit does not make the old credential safe. Revoke or rotate it, then remove the exposed value from the relevant history and storage according to the incident process.

## Understand ASP.NET Core Data Protection

The Data Protection system provides APIs for protecting and unprotecting payloads. ASP.NET Core components use it to secure authentication cookies, antiforgery tokens, and other framework data. Applications can also use it for short protected payloads when appropriate.

A simple service can protect a value:

~~~csharp
using Microsoft.AspNetCore.DataProtection;

public sealed class InviteTokenProtector(IDataProtectionProvider provider)
{
    private readonly IDataProtector _protector =
        provider.CreateProtector("StudyHub.InviteToken.v1");

    public string Protect(string value) => _protector.Protect(value);

    public string Unprotect(string protectedValue) =>
        _protector.Unprotect(protectedValue);
}
~~~

The purpose string separates uses of protected data. Use a stable, specific purpose and version it when the payload format changes. A protected string should still have an expiration and authorization policy when the application requires them. Data Protection is not a substitute for storing an account's password correctly.

## Persist keys across restarts and instances

By default, keys may be stored in a local location suitable for development. In production, configure a durable key ring accessible to the app instances that need to read the same protected data. For example, a mounted protected directory can be used:

~~~csharp
using Microsoft.AspNetCore.DataProtection;

builder.Services.AddDataProtection()
    .SetApplicationName("StudyHub")
    .PersistKeysToFileSystem(new DirectoryInfo(builder.Configuration["DataProtection:KeyPath"]!));
~~~

Use a secure storage location with appropriate operating-system permissions. Protect keys at rest with a supported certificate or key-management service when required by the threat model. Do not persist raw key-ring files in the source repository or public web root.

All instances that need to decrypt the same cookies or payloads must use compatible application names and key rings. If each container creates an ephemeral independent key ring, restarts or load balancing can invalidate cookies and protected data.

Key-ring access is sensitive. Back it up securely, restrict readers, and plan key rotation. Losing the key ring may make previously protected data unreadable. Sharing keys too broadly increases the impact of compromise.

## Distinguish encryption from encoding and hashing

- **Encoding** changes representation but does not protect secrecy. Base64 is not encryption.
- **Encryption or protection** can be reversed by a party with the correct key.
- **Hashing** is one-way and used for comparisons or integrity; password hashing should use a dedicated password-hashing system such as Identity's implementation.

Do not encrypt a password with a reversible application key. Store user passwords through a trusted account system such as ASP.NET Core Identity, which uses password hashing. Use Data Protection for protected payloads that need to be recovered by the app, not as a general replacement for a database's access controls.

## Avoid common configuration mistakes

- **A secret appears in a commit:** rotate it immediately and remove it from active configuration.
- **An environment variable seems ignored:** check its exact hierarchical key and configuration provider order.
- **Cookies fail after deployment:** check whether all instances share a durable Data Protection key ring and application name.
- **A protected payload cannot be opened:** ensure the same purpose, key ring, and compatible app configuration are used.
- **Secrets leak through logs:** redact configuration values and authorization headers.
- **User Secrets is treated as production storage:** move deployed credentials into a protected production secret system.

## Exercises with answers

1. **Where should production database credentials be stored?**
   Answer: In a protected deployment configuration or managed secret store, not committed to the repository.

2. **What does `ConnectionStrings__School` represent?**
   Answer: The environment-variable form of the hierarchical configuration key `ConnectionStrings:School`.

3. **Is .NET Secret Manager encrypted production storage?**
   Answer: No. It is a development tool and should not be treated as a production vault.

4. **What is Data Protection used for in ASP.NET Core?**
   Answer: Protecting payloads such as authentication cookies and antiforgery tokens, among other framework data.

5. **Why must multiple app instances share a compatible key ring?**
   Answer: So one instance can unprotect data created by another, such as an authentication cookie.

6. **Is Base64 encryption?**
   Answer: No. It is an encoding that can be reversed without a secret key.

7. **Should password values be protected with a reversible Data Protection key?**
   Answer: No. Use a password-hashing system such as ASP.NET Core Identity.

## Solved coding challenge: persist Data Protection keys

Configure a shared key directory and a stable application name from deployment configuration. The directory must be durable, private, and accessible only to the app instances that need it.

~~~csharp
using Microsoft.AspNetCore.DataProtection;

var keyPath = builder.Configuration["DataProtection:KeyPath"]
    ?? throw new InvalidOperationException("Data Protection key path is missing.");

builder.Services.AddDataProtection()
    .SetApplicationName("LearningPortal")
    .PersistKeysToFileSystem(new DirectoryInfo(keyPath));
~~~

For local development, set `DataProtection:KeyPath` to a private writable directory outside the repository. In deployment, mount a durable protected location shared by the instances that must read the same cookies. Configure encryption at rest with a supported key-management mechanism where required.

**Why this is a solution:** the app name and key storage are explicit, so protected payloads remain readable across process restarts and instances that share the configured key ring.

## Chapter recap

- Keep secrets outside source control and use separate credentials per environment.
- Secret Manager is a local development tool, not a production vault.
- Data Protection secures framework payloads using keys and purpose isolation.
- Persist and protect a compatible key ring for multi-instance deployments.
- Rotate exposed secrets and do not confuse encoding, encryption, and password hashing.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
