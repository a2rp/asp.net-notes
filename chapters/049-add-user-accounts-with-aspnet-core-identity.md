# Chapter 049 - Add User Accounts with ASP.NET Core Identity

ASP.NET Core Identity is a membership system for application accounts. It provides user and role models, password hashing, sign-in support, security tokens, lockout features, and integration with an EF Core data store. It saves developers from inventing their own password storage and account security system.

Identity is not the same as an external identity provider. It can manage local accounts for an app, while an external provider can authenticate users through a separate identity system. Choose an approach that fits the application and its account requirements.

## Create an application user

Start with `IdentityUser` when the built-in fields are enough. Add a small custom user type only when the application needs extra account data:

~~~csharp
using Microsoft.AspNetCore.Identity;

public sealed class ApplicationUser : IdentityUser
{
    public string? DisplayName { get; set; }
}
~~~

Do not store a plain-text password or manually create a password-hash field. Identity handles password hashing and verification. Avoid putting sensitive profile data in identity claims or user tables without a clear need.

## Create the Identity database context

For EF Core storage, derive the context from the appropriate Identity context:

~~~csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

public sealed class ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : IdentityDbContext<ApplicationUser>(options)
{
}
~~~

The context includes Identity tables for users, roles, claims, logins, and tokens. Add application data to the same context only when a shared database and migration strategy make sense. Some systems keep account and business data in separate contexts.

## Register Identity services

A Razor Pages web app can register an EF Core provider and Identity services in `Program.cs`:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var connectionString = builder.Configuration.GetConnectionString("Accounts")
    ?? throw new InvalidOperationException("Missing Accounts connection string.");

builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlite(connectionString));

builder.Services.AddDefaultIdentity<ApplicationUser>(options =>
{
    options.SignIn.RequireConfirmedAccount = true;
    options.Password.RequiredLength = 12;
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(10);
})
.AddEntityFrameworkStores<ApplicationDbContext>();

builder.Services.AddRazorPages();

var app = builder.Build();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
~~~

The app must include packages and UI components appropriate to the selected Identity setup. A template or scaffolded UI supplies registration, login, logout, and related pages. Registering services alone does not create a complete user interface or guarantee email confirmation is configured.

Authentication middleware runs before authorization so the request's identity is available. The identity cookie configuration and other security options should be reviewed for the app's requirements.

## Create the Identity schema

Identity uses EF Core tables. Add a migration and apply it in development:

~~~powershell
dotnet ef migrations add CreateIdentitySchema
dotnet ef database update
~~~

Review the migration and use a deliberate deployment process for production. Do not check in real passwords or production connection strings. Make sure the database is backed up and protected with least-privilege credentials.

## Use UserManager and SignInManager

`UserManager<TUser>` handles user operations such as creating accounts, finding users, and checking password rules. `SignInManager<TUser>` coordinates sign-in and sign-out behavior. Use these services instead of writing password comparisons or issuing authentication cookies by hand.

A service can create an account:

~~~csharp
public sealed class AccountService(UserManager<ApplicationUser> users)
{
    public async Task<IdentityResult> RegisterAsync(
        string email,
        string password,
        string displayName)
    {
        var user = new ApplicationUser
        {
            UserName = email,
            Email = email,
            DisplayName = displayName.Trim()
        };

        return await users.CreateAsync(user, password);
    }
}
~~~

Identity validates the password against its configured rules and stores a password hash. Check the returned `IdentityResult` and show safe validation errors. Do not reveal whether an account exists when that information should remain private.

To sign in, use `SignInManager.PasswordSignInAsync` with the app's lockout and persistence policy. To sign out, use the corresponding sign-out method. Use framework-managed confirmation and reset-token flows for email confirmation and password reset.

## Configure password and lockout rules

Password requirements should be chosen as part of an account security policy. Length is important, and the application should support password managers and long passphrases. Avoid unnecessary composition rules that make passwords hard to use without meaningfully improving security.

Lockout can slow repeated password guessing, but poorly designed lockout can be abused to deny service to a victim. Combine rate limiting, monitoring, safe recovery flows, and a deliberate lockout policy. Multi-factor authentication can add protection for sensitive accounts and actions.

Email confirmation should use a real delivery and verification flow. Do not mark an account confirmed merely because the user typed an address. Reset and confirmation tokens should be handled by the framework, sent through a trusted channel, and not logged or exposed.

## Protect application pages

Use authorization on pages or controllers that require a signed-in user. Razor Pages can use authorization conventions; controllers and API endpoints can use authorization attributes or endpoint policies. Do not assume that showing or hiding a link protects the underlying action.

Identity can authenticate an account, but application authorization still decides which records the user may access. For example, a signed-in learner should only see their own private progress unless a role or policy grants broader access.

## Keep account security in mind

- Store secrets and connection strings in protected configuration.
- Require HTTPS for credential and cookie traffic.
- Use secure cookie settings and review cross-site request protection.
- Apply rate limits to registration, sign-in, and recovery endpoints.
- Use generic messages where account enumeration is a concern.
- Protect email confirmation and password reset tokens.
- Monitor unusual sign-in activity without logging credentials.
- Plan account recovery and support processes before launch.

## Exercises with answers

1. **What does ASP.NET Core Identity provide?**
   Answer: Account, password, sign-in, role, token, lockout, and data-store integration features.

2. **Should an application store a plain-text password?**
   Answer: Never. Use Identity's password-handling services.

3. **What does `UserManager` do?**
   Answer: It performs user account operations such as creation and lookup and applies configured identity rules.

4. **What does `SignInManager` do?**
   Answer: It coordinates sign-in and sign-out flows for the configured authentication scheme.

5. **Does registering Identity services automatically provide every registration and login page?**
   Answer: No. The app needs the appropriate UI, template pages, or its own pages.

6. **Why can account lockout create a risk if designed carelessly?**
   Answer: An attacker could repeatedly lock out another user's account and deny access.

7. **Does successful sign-in mean the user may access every record?**
   Answer: No. Authorization must still check roles, policies, and resource ownership.

## Solved coding challenge: register an account safely

Implement a registration operation using `UserManager`. Trim the display name, use the email as the initial username, return Identity's result, and never handle the password as a stored field.

~~~csharp
using Microsoft.AspNetCore.Identity;

public sealed class RegistrationService(UserManager<ApplicationUser> users)
{
    public async Task<IdentityResult> RegisterAsync(
        string email,
        string password,
        string displayName)
    {
        var normalizedEmail = email.Trim();
        var name = displayName.Trim();

        if (normalizedEmail.Length == 0 || name.Length == 0)
        {
            return IdentityResult.Failed(new IdentityError
            {
                Code = "InvalidInput",
                Description = "Email and display name are required."
            });
        }

        var user = new ApplicationUser
        {
            UserName = normalizedEmail,
            Email = normalizedEmail,
            DisplayName = name
        };

        return await users.CreateAsync(user, password);
    }
}
~~~

The caller must check `result.Succeeded` and present safe errors. A production registration flow should also send a confirmation message, apply rate limits, and avoid revealing account existence through inconsistent responses.

**Why this is a solution:** account creation uses `UserManager`, the password is passed to Identity for hashing and policy checks, and the application does not store or compare plaintext credentials itself.

## Chapter recap

- Identity provides established account and sign-in building blocks.
- Use Identity managers for account creation and sign-in behavior.
- Configure EF Core storage, migrations, password policy, lockout, and confirmation deliberately.
- Authentication identifies users; authorization limits access to actions and data.
- Protect credentials, tokens, cookies, recovery flows, and account endpoints.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
