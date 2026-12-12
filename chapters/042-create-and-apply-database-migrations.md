# Chapter 042 - Create and Apply Database Migrations

A database schema changes as an application evolves. EF Core migrations record those model changes as source files that can create or update a database schema. They let a team review schema evolution and apply it consistently to development, test, and production environments.

A migration is not a backup and is not the same as creating a fresh database. It represents a change from one known model state to another. Review migration code before applying it, especially when it drops or renames columns or tables.

## Install and prepare migration tools

The project needs the EF Core design package and the command-line tool that matches the EF Core version. Add the design dependency to the project when it is not already present:

~~~powershell
dotnet add package Microsoft.EntityFrameworkCore.Design
~~~

Install or update the `dotnet-ef` tool using a version compatible with the project's EF Core packages. Run migration commands from the project or specify the project and startup project when they differ.

Confirm that the context is registered and the project builds before adding a migration. Design-time creation of the context must be possible through the startup project configuration or an explicit design-time factory.

## Add the first migration

Create a migration from the current model:

~~~powershell
dotnet ef migrations add InitialCreate
~~~

EF Core creates migration source files and a model snapshot. The migration contains operations such as creating tables, columns, keys, and indexes. The snapshot records the model state used to identify changes in future migrations.

Review the generated files. Check that table names, required fields, lengths, keys, relationships, and indexes match the intended design. Correct the model and regenerate or edit the migration carefully if it is wrong.

## Apply a migration locally

Update the development database to the latest migration:

~~~powershell
dotnet ef database update
~~~

EF Core applies pending migration operations and records which migrations have been applied. Verify the database path and active environment before running the command. A relative SQLite connection string may create a database under the command's current working directory.

Useful commands include:

~~~powershell
dotnet ef migrations list
dotnet ef migrations remove
dotnet ef migrations script
~~~

`migrations remove` is for removing the most recent migration that has not been applied to a database. If a migration has already been shared or deployed, do not rewrite history casually. Create a new migration that corrects the schema instead.

## Understand migration source

A migration has an `Up` method that applies the change and a `Down` method that attempts to reverse it. For example, a migration can create a table:

~~~csharp
migrationBuilder.CreateTable(
    name: "Courses",
    columns: table => new
    {
        Id = table.Column<int>(nullable: false)
            .Annotation("Sqlite:Autoincrement", true),
        Title = table.Column<string>(maxLength: 120, nullable: false)
    },
    constraints: table =>
    {
        table.PrimaryKey("PK_Courses", x => x.Id);
    });
~~~

Generated details vary by provider. Read migration code before applying it. A migration that drops a column can destroy data. A `Down` method may not restore data lost by `Up`.

## Create a deployment script

A SQL script can be reviewed and applied by a deployment process:

~~~powershell
dotnet ef migrations script --output migration.sql
~~~

For production, prefer a deliberate deployment plan. Review the SQL, back up important data, understand locks and duration, and coordinate the application code with the schema. A migration can be applied before or after a code rollout depending on whether the change is backward-compatible.

For safer rollout, use an expand-and-contract pattern: first add schema that works with both old and new code, deploy the application change, migrate data if needed, then remove obsolete schema in a later release after old code is no longer running.

## Avoid automatic production schema changes at startup

Calling `Database.Migrate()` automatically at every app start may be convenient locally, but production applications often use a separate migration step. Multiple instances may start at the same time, database permissions may be too broad, and a long migration can delay or fail app startup.

Use an explicit release pipeline or reviewed migration script for production. Grant the running application only the database permissions it requires, and use a separate migration identity when appropriate.

## Handle data migrations and renames

When renaming a property, EF Core may interpret the change as drop-and-add if it cannot infer the intended rename. Review the migration and use a rename operation when the existing data should be preserved.

For a data transformation, add explicit migration logic with a clear rollback strategy. Test it against a copy of representative data. Schema changes that delete or reshape data deserve backup and recovery planning.

## Resolve common migration problems

- **Tool not found:** install the command-line tool or use a local tool manifest.
- **Context cannot be created:** check startup configuration, context constructor, and design-time services.
- **No changes detected:** confirm that the entity is included in the model and that the snapshot is current.
- **Wrong database updated:** inspect the active configuration and connection string before repeating the command.
- **Migration drops data unexpectedly:** stop, review the generated operations, and change the migration before applying it.
- **Different branches add migrations:** merge migration histories carefully and regenerate or reconcile snapshots intentionally.

## Exercises with answers

1. **What does an EF Core migration represent?**
   Answer: A versioned change to the database schema based on the model.

2. **What command creates a migration named `InitialCreate`?**
   Answer: `dotnet ef migrations add InitialCreate`.

3. **What command applies pending migrations to the configured database?**
   Answer: `dotnet ef database update`.

4. **What is the model snapshot used for?**
   Answer: It records the model state used to compare and generate future migrations.

5. **Why review a migration before applying it?**
   Answer: Generated operations may drop or alter data in ways the developer did not intend.

6. **Should a migration that has been deployed generally be removed from history?**
   Answer: No. Create a new corrective migration so environments can share a consistent history.

7. **Why use a separate production migration step?**
   Answer: It allows review, controlled credentials, backups, and coordination without making every app instance migrate during startup.

## Solved coding challenge: add a course code safely

A `Course` table already has `Id` and `Title`. Add a required `Code` field that is unique, and create a migration named `AddCourseCode`. Do not silently drop or recreate the table.

Model configuration:

~~~csharp
modelBuilder.Entity<Course>(entity =>
{
    entity.Property(course => course.Code)
        .IsRequired()
        .HasMaxLength(24);
    entity.HasIndex(course => course.Code).IsUnique();
});
~~~

Add a property to the entity:

~~~csharp
public string Code { get; set; } = "";
~~~

Create and review the migration:

~~~powershell
dotnet ef migrations add AddCourseCode
dotnet ef migrations script
~~~

If existing rows are present, a new required column may need a safe backfill or a staged nullable-to-required migration. Do not apply a required column with an unsafe default without considering existing data. After reviewing the migration and plan, apply it to the local database with `dotnet ef database update`.

**Why this is a solution:** the unique index enforces the code rule in the database, while migration review prevents accidental data loss. Existing data requires an intentional backfill before the field can safely become required.

## Chapter recap

- Migrations version database schema changes alongside application code.
- Generate, inspect, and test every migration before applying it.
- Use scripts or controlled release steps for production changes.
- Do not rewrite migrations that have already been deployed; add a corrective migration.
- Plan data preservation, rollback, and compatibility for risky changes.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
