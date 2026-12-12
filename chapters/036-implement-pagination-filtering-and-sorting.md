# Chapter 036 - Implement Pagination, Filtering, and Sorting

A collection endpoint can contain thousands or millions of records. Returning every record in one response is slow, expensive, and difficult for a client to use. Filtering narrows the collection, sorting makes the order predictable, and pagination returns a manageable section.

These features are part of the API contract. Define parameter names, defaults, limits, sort keys, and response metadata clearly.

## Filter a collection

Use query parameters for optional filters:

~~~http
GET /api/products?category=books&minPrice=5&maxPrice=25
~~~

The endpoint should validate filters and apply them before paging. Do not construct SQL by concatenating untrusted text. With LINQ, build a query using parameterized expressions:

~~~csharp
app.MapGet("/api/products", (string? category, decimal? minPrice, decimal? maxPrice) =>
{
    var query = SampleProducts.AsQueryable();

    if (!string.IsNullOrWhiteSpace(category))
    {
        query = query.Where(product => product.Category == category.Trim());
    }
    if (minPrice is not null)
    {
        query = query.Where(product => product.Price >= minPrice.Value);
    }
    if (maxPrice is not null)
    {
        query = query.Where(product => product.Price <= maxPrice.Value);
    }

    return Results.Ok(query.ToList());
});
~~~

This sample uses an in-memory collection. With a database provider, keep the query as an `IQueryable` and execute it after filters, sort, and page bounds are applied. Be careful with case sensitivity because database collation rules can differ.

## Sort with an allowlist

Clients can request a sort key and direction:

~~~http
GET /api/products?sortBy=price&direction=desc
~~~

Never treat arbitrary client text as a property name in dynamic SQL. Map allowed values to known expressions:

~~~csharp
var sortBy = requestedSort?.Trim().ToLowerInvariant();
var descending = string.Equals(direction, "desc", StringComparison.OrdinalIgnoreCase);

query = sortBy switch
{
    "name" => descending
        ? query.OrderByDescending(item => item.Name)
        : query.OrderBy(item => item.Name),
    "price" => descending
        ? query.OrderByDescending(item => item.Price)
        : query.OrderBy(item => item.Price),
    _ => query.OrderBy(item => item.Id)
};
~~~

Use a deterministic secondary key when the main sort field can have duplicates. For example, sort by price and then id. A stable order is important so records do not jump between pages unexpectedly.

## Use offset pagination

Offset pagination uses a page number and page size. For page 3 with 20 records per page, skip 40 and take 20:

~~~csharp
var page = Math.Max(requestedPage ?? 1, 1);
var pageSize = Math.Clamp(requestedPageSize ?? 20, 1, 100);
var items = query
    .OrderBy(item => item.Name)
    .ThenBy(item => item.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .ToList();
~~~

Clamp values to sensible bounds. Also avoid integer overflow when multiplying values from untrusted input. For large datasets, use checked arithmetic or calculate and validate the offset with a wider type before applying it.

An API response can include page metadata:

~~~csharp
var totalCount = query.Count();
var items = query
    .OrderBy(item => item.Id)
    .Skip(offset)
    .Take(pageSize)
    .ToList();

return Results.Ok(new PagedResponse<ProductResponse>(items, page, pageSize, totalCount));

record PagedResponse<T>(IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount);
~~~

A separate count query can be expensive. Decide whether total count is needed. If the client only needs next and previous links, it may be possible to fetch one extra item instead of computing the full count.

Offset pagination is simple but can become slow for large offsets, and changes to data can shift page boundaries while a client is paging.

## Use cursor pagination for changing data

Cursor pagination continues from a stable key, such as the last seen id or timestamp:

~~~http
GET /api/products?afterId=500&pageSize=20
~~~

The query can select records with an id greater than the cursor, order by id, and take the next set. The response includes a cursor for the next request. A cursor should be treated as an opaque value by clients and validated by the server.

For a sort on a non-unique field such as creation time, include a unique tie-breaker such as id in the cursor. Otherwise records with the same timestamp may be skipped or repeated. Cursor design is more complex but often works better for large, frequently changing collections.

## Apply filtering, ordering, and paging in the right order

A typical order is:

1. Start with the authorized dataset.
2. Apply validated filters.
3. Apply an allowed, deterministic sort.
4. Apply pagination.
5. Project the selected values into a response DTO.

Authorization comes first so a page cannot reveal records from another user or tenant. Avoid loading all rows into memory before filtering and paging. Execute as much as possible in the database query.

Example with Entity Framework-style query composition:

~~~csharp
IQueryable<Product> query = db.Products
    .Where(product => product.OwnerId == currentUserId);

if (!string.IsNullOrWhiteSpace(category))
{
    query = query.Where(product => product.Category == category);
}

var items = await query
    .OrderBy(product => product.Name)
    .ThenBy(product => product.Id)
    .Skip(offset)
    .Take(pageSize)
    .Select(product => new ProductResponse(product.Id, product.Name, product.Price))
    .ToListAsync(cancellationToken);
~~~

The owner filter demonstrates an authorization boundary. It must be derived from trusted identity, not a user-supplied `ownerId` query value.

## Design clear collection responses

Decide whether the API returns an array directly or an envelope containing items and metadata. An envelope can support page information:

~~~json
{
  "items": [
    { "id": 1, "name": "Pencil", "price": 1.25 }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 1
}
~~~

Use one response shape consistently. Define what happens when a page is empty, a filter has no matches, or a page number is beyond the last page. Usually an empty `items` list is a successful response, not a 404.

## Exercises with answers

1. **Should filters be applied before pagination?**
   Answer: Yes. Otherwise each page may have incorrect results or too few matching records.

2. **Why cap page size?**
   Answer: To prevent oversized responses and unbounded server work.

3. **Why allowlist sort keys?**
   Answer: To avoid unsafe dynamic query construction and to define supported sorting behavior.

4. **Why add a unique secondary sort key?**
   Answer: It makes the ordering deterministic when the primary sort field contains ties.

5. **What is a weakness of offset pagination for very large offsets?**
   Answer: It can become slow, and concurrent data changes can shift page boundaries.

6. **What is a cursor useful for?**
   Answer: Continuing from a stable position without skipping a large number of preceding rows.

7. **Should a client-supplied owner id define which records the user may see?**
   Answer: No. Derive the user's scope from trusted authentication and authorization context.

## Solved coding challenge: searchable catalog

Build a GET endpoint that filters products by an optional name fragment, sorts by name or price, and returns a bounded page. The example uses a list for clarity.

~~~csharp
var products = new List<Product>
{
    new(1, "Notebook", "stationery", 4.50m),
    new(2, "Pencil", "stationery", 1.25m),
    new(3, "Desk lamp", "home", 18.00m),
    new(4, "Reading lamp", "home", 15.00m)
};

app.MapGet("/api/products", (
    string? search,
    string? sortBy,
    int? page,
    int? pageSize) =>
{
    var currentPage = Math.Max(page ?? 1, 1);
    var size = Math.Clamp(pageSize ?? 2, 1, 50);
    var filtered = products.AsQueryable();

    if (!string.IsNullOrWhiteSpace(search))
    {
        var term = search.Trim();
        filtered = filtered.Where(item => item.Name.Contains(
            term,
            StringComparison.OrdinalIgnoreCase));
    }

    var ordered = string.Equals(sortBy, "price", StringComparison.OrdinalIgnoreCase)
        ? filtered.OrderBy(item => item.Price).ThenBy(item => item.Id)
        : filtered.OrderBy(item => item.Name).ThenBy(item => item.Id);

    var total = ordered.Count();
    var offset = (currentPage - 1) * size;
    var items = ordered.Skip(offset).Take(size).ToList();

    return Results.Ok(new PagedResponse<Product>(items, currentPage, size, total));
});

record Product(int Id, string Name, string Category, decimal Price);
record PagedResponse<T>(IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount);
~~~

For a database-backed endpoint, perform filtering, ordering, projection, and paging in the database. Add an authorization filter before the public search when the catalog is not public.

**Why this is a solution:** search is optional, sort options are constrained, page size is capped, results have stable ordering, and the response reports pagination metadata.

## Chapter recap

- Filter before sorting and pagination.
- Bound page size and validate all query parameters.
- Use an allowlist of sort keys and deterministic ordering.
- Choose offset or cursor pagination based on dataset size and change patterns.
- Apply authorization before returning a page of records.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
