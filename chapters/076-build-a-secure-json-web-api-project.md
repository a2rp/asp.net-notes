# Chapter 076 - Build a Secure JSON API Project

This project designs a small API for personal notes. An authenticated user can create and list their own notes. The main security rule is that the server derives the owner from the authenticated identity, never from an untrusted request field.

## Define API input and output models

```csharp
using System.ComponentModel.DataAnnotations;

public sealed class CreateNoteRequest
{
    [Required, StringLength(120, MinimumLength = 2)]
    public string Title { get; init; } = "";

    [Required, StringLength(5000, MinimumLength = 1)]
    public string Body { get; init; } = "";
}

public sealed record NoteResponse(int Id, string Title, string Body, DateTime CreatedUtc);
```

The client cannot submit an owner ID, database ID, or creation timestamp. The response type includes only fields this API intends to expose.

## Store the note owner

```csharp
public sealed class Note
{
    public int Id { get; set; }
    public required string OwnerId { get; set; }
    public required string Title { get; set; }
    public required string Body { get; set; }
    public DateTime CreatedUtc { get; set; } = DateTime.UtcNow;
}
```

Add a `DbSet<Note>` to the application context and create a migration. The owner identifier should match the stable user identifier from the identity system.

## Require authentication

Configure an authentication scheme appropriate for the application, register authorization, and place the middleware in the correct order:

```csharp
builder.Services.AddAuthentication(/* configured scheme */);
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
```

The omitted scheme configuration must validate the issuer, audience, signing credentials, and token lifetime for the actual identity provider. Never accept an unsigned token or skip validation to make a development request work.

## Create protected endpoints

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[ApiController]
[Route("api/notes")]
[Authorize]
public sealed class NotesController(NoteDbContext db) : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IReadOnlyList<NoteResponse>>> GetMine(CancellationToken token)
    {
        var ownerId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrWhiteSpace(ownerId))
        {
            return Unauthorized();
        }

        var notes = await db.Notes.AsNoTracking()
            .Where(note => note.OwnerId == ownerId)
            .OrderByDescending(note => note.CreatedUtc)
            .Select(note => new NoteResponse(note.Id, note.Title, note.Body, note.CreatedUtc))
            .ToListAsync(token);

        return Ok(notes);
    }

    [HttpPost]
    public async Task<ActionResult<NoteResponse>> Create(
        CreateNoteRequest request,
        CancellationToken token)
    {
        var ownerId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrWhiteSpace(ownerId))
        {
            return Unauthorized();
        }

        var note = new Note
        {
            OwnerId = ownerId,
            Title = request.Title.Trim(),
            Body = request.Body.Trim()
        };

        db.Notes.Add(note);
        await db.SaveChangesAsync(token);

        var response = new NoteResponse(note.Id, note.Title, note.Body, note.CreatedUtc);
        return CreatedAtAction(nameof(GetMine), response);
    }
}
```

The `ApiController` behavior validates request models and returns a client error for invalid input. The query filters by the authenticated user's identifier, so one user's list does not include another user's notes.

## Use clear status codes

- `200 OK` for a successful read.
- `201 Created` after creating a resource.
- `400 Bad Request` for malformed or invalid input.
- `401 Unauthorized` when authentication is missing or invalid.
- `403 Forbidden` when the user is authenticated but lacks permission.
- `404 Not Found` when a resource does not exist or should not be revealed.

Use consistent problem responses for errors. Do not include stack traces, SQL, or secrets in an API response.

## Secure the full request path

- Require HTTPS in deployment.
- Validate tokens and use short, appropriate lifetimes.
- Apply rate limits to sensitive or expensive routes.
- Limit request size and validate every field on the server.
- Use parameterized data access through EF Core.
- Avoid logging bearer tokens, passwords, or complete private request bodies.
- Add authorization checks to every operation that accesses a specific record.
- Keep secrets outside source control and rotate them when exposed.

## Test the security rules

Use integration tests with a test authentication handler or test identity. Verify that an unauthenticated caller gets `401`, invalid input is rejected, and one user cannot access another user's note. Use a temporary test database rather than production data.

## Exercises with answers

1. **Why does `CreateNoteRequest` omit `OwnerId`?**
   **Answer:** The server must derive the owner from the validated identity; allowing the caller to choose it could let them create data for someone else.
2. **What is the difference between `401` and `403`?**
   **Answer:** `401` means authentication is missing or invalid; `403` means the caller is authenticated but lacks permission.
3. **Why filter the list query by `ownerId`?**
   **Answer:** Authentication alone does not grant access to every user's records.
4. **Should an API return a database exception message to its caller?**
   **Answer:** No. Return a safe, stable error and keep diagnostic details in protected logs.
5. **Which token checks are essential?**
   **Answer:** Validate signature, issuer, audience, and expiration or lifetime using trusted configuration.

## Solved coding challenge

**Challenge:** Add a protected endpoint to fetch one note, returning `404` when it is missing or belongs to another user.

```csharp
[HttpGet("{id:int}")]
public async Task<ActionResult<NoteResponse>> GetOne(int id, CancellationToken token)
{
    var ownerId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    if (string.IsNullOrWhiteSpace(ownerId))
    {
        return Unauthorized();
    }

    var note = await db.Notes.AsNoTracking()
        .Where(item => item.Id == id && item.OwnerId == ownerId)
        .Select(item => new NoteResponse(item.Id, item.Title, item.Body, item.CreatedUtc))
        .SingleOrDefaultAsync(token);

    return note is null ? NotFound() : Ok(note);
}
```

**Why this is a solution:** The database query applies both the requested identifier and authenticated owner filter. A caller cannot learn whether another user's note exists by changing the ID.

## Chapter recap

- Separate request models, database entities, and response models.
- Derive ownership from a validated authenticated identity.
- Authenticate and authorize every protected operation.
- Return stable status codes and safe error details.
- Test both allowed and denied access paths.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
