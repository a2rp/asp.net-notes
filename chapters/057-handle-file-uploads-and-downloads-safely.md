# Chapter 057 - Handle File Uploads and Downloads Safely

File uploads and downloads let users exchange documents, images, and other files with an ASP.NET Core app. Files are untrusted input. A filename, extension, content type, and size reported by the client can all be misleading.

Treat storage and download access as security boundaries. Store files outside the public web root unless they are intentionally public, generate server-side storage names, enforce limits, and authorize every download.

## Build an upload form

An HTML form must use multipart encoding for files:

~~~cshtml
<form method="post" enctype="multipart/form-data">
    <label for="document">Choose a document</label>
    <input id="document" name="document" type="file" accept=".pdf,.txt">
    <button type="submit">Upload</button>
</form>
~~~

The `accept` attribute is a browser hint only. A caller can ignore it and send any file. The server must validate the request and content.

## Validate and store a small upload

For a small bounded file, ASP.NET Core can bind an `IFormFile`. Generate a new storage name and write into a dedicated directory that is not executable and is outside the public web root:

~~~csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Upload(
    IFormFile document,
    CancellationToken cancellationToken)
{
    const long maxBytes = 5 * 1024 * 1024;
    var allowedExtensions = new HashSet<string>(StringComparer.OrdinalIgnoreCase)
    {
        ".pdf", ".txt"
    };

    if (document is null || document.Length == 0 || document.Length > maxBytes)
    {
        ModelState.AddModelError("document", "Choose a non-empty file up to 5 MB.");
        return View();
    }

    var extension = Path.GetExtension(document.FileName);
    if (!allowedExtensions.Contains(extension))
    {
        ModelState.AddModelError("document", "Only PDF and text files are accepted.");
        return View();
    }

    var storageName = Path.GetRandomFileName() + extension.ToLowerInvariant();
    var uploadRoot = configuration["FileStorage:Root"]
        ?? throw new InvalidOperationException("File storage path is not configured.");
    Directory.CreateDirectory(uploadRoot);
    var fullPath = Path.Combine(uploadRoot, storageName);

    await using var output = new FileStream(
        fullPath,
        FileMode.CreateNew,
        FileAccess.Write,
        FileShare.None);
    await document.CopyToAsync(output, cancellationToken);

    return RedirectToAction("Index");
}
~~~

This is a beginner example. A production flow should also enforce request and multipart size limits at the server and hosting layers, check allowed content rather than trusting only extensions, consider malware scanning, record metadata in a database, and clean up partial files on failure.

Do not use `document.FileName` as a path. It can contain unexpected characters or path components. Save the original display name only if needed, encode it when displaying, and never use it as the storage path.

## Check content carefully

An extension allowlist is only one check. The client-supplied `ContentType` is also untrusted. Depending on file types and risk, inspect file signatures, parse the file with a safe library, scan it, and reject malformed data. A file signature check alone does not prove that the content is harmless.

Set a reasonable maximum size and maximum number of uploaded files. Large files can consume memory, disk, CPU, or network bandwidth. For larger files, use streaming instead of buffering the entire file into memory and configure request body limits intentionally.

Store files in a dedicated location with minimal permissions. Disable execute permissions. Keep uploads out of the app's code and public asset directories. Restrict access to the storage directory and encrypt data at rest when required.

## Store file metadata

The application usually stores metadata in a database and file bytes in a storage system:

~~~csharp
public sealed record StoredDocument(
    Guid Id,
    string StorageName,
    string DisplayName,
    string ContentType,
    long Size,
    string OwnerUserId);
~~~

Use a random or generated storage key. Store an owner id from trusted authentication state, not a form field. A production system should coordinate file storage and database records, handle cleanup when one operation fails, and prevent metadata from pointing to missing or untrusted files.

## Authorize and serve downloads

A download endpoint should find metadata using a server-generated id, check permission, and return the file as an attachment:

~~~csharp
[Authorize]
[HttpGet("documents/{id:guid}/download")]
public async Task<IActionResult> Download(Guid id, CancellationToken cancellationToken)
{
    var document = await documents.GetAsync(id, cancellationToken);
    if (document is null)
    {
        return NotFound();
    }

    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    if (document.OwnerUserId != userId)
    {
        return NotFound();
    }

    var stream = await storage.OpenReadAsync(document.StorageName, cancellationToken);
    return File(stream, "application/octet-stream", document.DisplayName);
}
~~~

The storage service should resolve only server-generated names within the configured root. The controller checks authorization before returning the stream. Returning 404 for an inaccessible private file can avoid disclosing whether it exists, depending on the application's policy.

Use a safe content type and force attachment downloads for untrusted content. Do not let a user choose an arbitrary response type that causes active content to run inline. Sanitize or encode the display filename in headers using framework APIs.

## Prevent path traversal

Never combine an untrusted filename directly with a storage root and then read or write it. A path such as `../../some-file` can attempt to escape the intended directory. Generate storage names on the server and retrieve them through a database lookup or an opaque identifier.

If a design must accept a path-like key, normalize and verify that the final resolved path remains inside the allowed directory. Prefer not to expose filesystem paths at all.

## Consider retention and privacy

Define how long uploads are kept, how users delete them, how backups retain them, and how access is audited. Sensitive files need access checks on every request. Do not expose private storage through static-file middleware. Ensure temporary files are cleaned up after errors or expired operations.

## Exercises with answers

1. **Is the HTML `accept` attribute a server security check?**
   Answer: No. It only guides the browser. Validate on the server.

2. **Why generate a storage filename on the server?**
   Answer: To avoid path traversal, collisions, unsafe names, and overwriting existing files.

3. **Is `IFormFile.ContentType` trustworthy?**
   Answer: No. It is supplied by the client and can be forged.

4. **Where should private uploads normally be stored?**
   Answer: In a dedicated private location outside the public web root with restricted permissions.

5. **Why enforce a file size limit?**
   Answer: To prevent excessive memory, disk, CPU, and network use.

6. **What should a download action check before returning a file?**
   Answer: That the file exists and the current user is authorized to access it.

7. **Why return untrusted files as attachments?**
   Answer: It reduces the chance that active content is rendered and executed in the application's origin.

## Solved coding challenge: accept a private text attachment

Implement a POST action that accepts only non-empty text files under 1 MB, gives the file a random server-side name, and stores it in a configured private directory.

~~~csharp
[Authorize]
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> UploadText(
    IFormFile file,
    CancellationToken cancellationToken)
{
    const long maximumSize = 1024 * 1024;
    if (file is null || file.Length is 0 or > maximumSize)
    {
        ModelState.AddModelError("file", "Choose a text file under 1 MB.");
        return View();
    }

    if (!string.Equals(Path.GetExtension(file.FileName), ".txt", StringComparison.OrdinalIgnoreCase))
    {
        ModelState.AddModelError("file", "Only text files are accepted.");
        return View();
    }

    var root = configuration["FileStorage:Root"]
        ?? throw new InvalidOperationException("File storage is not configured.");
    Directory.CreateDirectory(root);
    var storageName = Path.GetRandomFileName() + ".txt";
    var path = Path.Combine(root, storageName);

    await using var target = new FileStream(path, FileMode.CreateNew, FileAccess.Write, FileShare.None);
    await file.CopyToAsync(target, cancellationToken);

    // Save metadata and the authenticated owner's id through a service.
    return RedirectToAction("Index");
}
~~~

The file input uses `enctype="multipart/form-data"`. The configured directory must be private and outside the public web root. Add content inspection, request-size limits, malware scanning, metadata persistence, and cleanup for production use.

**Why this is a solution:** it applies authentication and antiforgery checks, enforces a size and extension allowlist, ignores the supplied filename for storage, and writes to configured private storage.

## Chapter recap

- Treat every uploaded file and its metadata as untrusted.
- Enforce size and content rules on the server.
- Store with generated names in private, non-executable storage.
- Authorize downloads and serve private files through controlled endpoints.
- Plan scanning, cleanup, retention, backups, and partial failure handling.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
