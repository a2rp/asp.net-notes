# Chapter 005 - Prepare C# and .NET Prerequisites

## Why learn a little C# first?

ASP.NET Core routes and pages are written in C#. You do not need to master every part of C# before starting a web app, but a few basics make web examples much easier to understand: variables, methods, classes, collections, nullable values, exceptions, and asynchronous code.

This chapter introduces these ideas with small examples. The following chapters use them in real HTTP handlers and application services.

## Variables and types

A variable stores a value that code can use. The type describes what kind of value it holds.

~~~csharp
string productName = "Blue mug";
int quantity = 4;
decimal unitPrice = 8.50m;
bool isAvailable = quantity > 0;

Console.WriteLine(productName);
Console.WriteLine(quantity * unitPrice);
~~~

Common types include:

- `string` for text.
- `int` for whole numbers within its range.
- `decimal` for exact base-10 arithmetic such as prices.
- `bool` for true or false.
- `DateTime` for date and time in older or general APIs. In new application models, choose date/time types based on the meaning of the value and its time zone.

Use a type that fits the concept. A product price should not use `double` just because it holds a number. A price generally needs decimal arithmetic.

## Conditions and methods

A condition chooses which code runs:

~~~csharp
if (quantity > 0)
{
    Console.WriteLine("In stock");
}
else
{
    Console.WriteLine("Out of stock");
}
~~~

A method groups work under a name and can accept inputs and return a result:

~~~csharp
static decimal CalculateTotal(decimal unitPrice, int quantity)
{
    if (unitPrice < 0 || quantity < 0)
    {
        throw new ArgumentOutOfRangeException(
            "Price and quantity must not be negative.");
    }

    return unitPrice * quantity;
}
~~~

Call the method with values:

~~~csharp
decimal total = CalculateTotal(8.50m, 3);
Console.WriteLine(total); // 25.50
~~~

The method validates its input before calculating. A check at the boundary helps prevent invalid values from traveling deeper into the application.

## Classes and records

A class can hold data and behavior. A record is convenient for values that are usually treated as data.

~~~csharp
public sealed record Product(int Id, string Name, decimal Price);

public sealed class Basket
{
    private readonly List<Product> products = new();

    public void Add(Product product)
    {
        products.Add(product);
    }

    public decimal Total()
    {
        return products.Sum(product => product.Price);
    }
}
~~~

`Product` is a data shape. `Basket` stores products and calculates a total. The `private` field cannot be changed directly by code outside the class, while the `public` methods form its usable interface.

## Collections and loops

A collection stores multiple values. `List<T>` is a common growable list.

~~~csharp
var names = new List<string> { "Asha", "Dev", "Mina" };

foreach (string name in names)
{
    Console.WriteLine(name);
}
~~~

`T` represents the element type. A `List<string>` contains strings; a `List<int>` contains integers. A dictionary stores values by key:

~~~csharp
var prices = new Dictionary<string, decimal>
{
    ["MUG-BLUE"] = 8.50m,
    ["NOTE-A5"] = 3.25m
};

if (prices.TryGetValue("MUG-BLUE", out decimal price))
{
    Console.WriteLine(price);
}
~~~

`TryGetValue` expresses that a key might not be present without throwing an exception for the ordinary missing-key case.

## Nullable values

Some data may be absent. A nullable reference type such as `string?` may hold either a string or `null`:

~~~csharp
string? displayName = null;
string label = displayName ?? "Guest";
~~~

The `??` operator uses the right-hand value when the left-hand value is null. The null-forgiving operator `!` tells the compiler to stop warning, but it does not make a null value safe at runtime. Prefer checking or handling a missing value.

A nullable value type such as `int?` can be a number or `null`:

~~~csharp
int? score = null;
if (score.HasValue)
{
    Console.WriteLine(score.Value);
}
~~~

In a form or API, missing input is a normal possibility. Validate it rather than assuming every request contains every field.

## Exceptions

An exception reports an operation that could not proceed normally. Use exceptions for unexpected or invalid operations, and handle them at a level that can respond usefully.

~~~csharp
static int ParseQuantity(string input)
{
    if (!int.TryParse(input, out int quantity) || quantity < 0)
    {
        throw new ArgumentException(
            "Enter a whole number greater than or equal to zero.",
            nameof(input));
    }

    return quantity;
}
~~~

For user input, a validation result may be more appropriate than throwing. Later chapters show HTTP validation responses. Do not catch all exceptions and silently continue, because that hides errors and can leave the app in an unknown state.

## Asynchronous methods

Web applications handle many requests. Asynchronous methods let a thread work on other tasks while waiting for operations such as database or network I/O.

~~~csharp
static async Task<string> LoadMessageAsync(HttpClient client)
{
    return await client.GetStringAsync("/message");
}
~~~

The example shows the shape of async code, but the relative address requires an `HttpClient` with a configured base address. In web apps, prefer the framework's configured `HttpClient` services when calling external services. Do not add `async` to a method unless it awaits asynchronous work.

Important rules:

- Use `Task` for asynchronous work that has no result and `Task<T>` when it returns a value.
- Use `await` to wait without blocking a thread synchronously.
- Avoid `.Result` and `.Wait()` in request handling because they can block threads and complicate error handling.
- Follow asynchronous library APIs end to end when the operation is I/O-bound.

## Exercises with answers

### 1. Which type is suitable for a whole item count?

**Answer:** `int` is a common choice for a count, provided its range is sufficient.

### 2. Which type is preferable for a monetary price in ordinary business calculations?

**Answer:** `decimal`, because it supports decimal arithmetic more predictably than binary floating point.

### 3. What does `string?` communicate?

**Answer:** The string may be `null`, so callers should consider the missing-value case.

### 4. What does `TryGetValue` help avoid?

**Answer:** It makes a missing dictionary key an ordinary result that can be checked, rather than using an exception for normal lookup failure.

### 5. When is `async` useful in a web application?

**Answer:** It is useful when a method awaits I/O such as database or network work, allowing a thread to handle other work while waiting.

### 6. Should every exception be caught and ignored?

**Answer:** No. Ignoring an exception can hide a failure and cause incorrect behavior. Handle it where the app can log it and produce an appropriate response, or let it reach the app's configured error handling.

## Coding challenge: Build an in-memory task list

Create a small C# class that can add a task, mark it done, and return a snapshot of all tasks. Reject a blank title. Marking an unknown ID should return `false`.

### Solution

~~~csharp
public sealed record TaskItem(int Id, string Title, bool IsDone);

public sealed class TaskList
{
    private readonly List<TaskItem> items = new();
    private int nextId = 1;

    public int Add(string title)
    {
        if (string.IsNullOrWhiteSpace(title))
        {
            throw new ArgumentException(
                "A task title is required.", nameof(title));
        }

        int id = nextId++;
        items.Add(new TaskItem(id, title.Trim(), false));
        return id;
    }

    public bool MarkDone(int id)
    {
        int index = items.FindIndex(item => item.Id == id);
        if (index < 0)
        {
            return false;
        }

        items[index] = items[index] with { IsDone = true };
        return true;
    }

    public IReadOnlyList<TaskItem> GetAll()
    {
        return items.ToArray();
    }
}
~~~

Example use:

~~~csharp
var tasks = new TaskList();
int taskId = tasks.Add("Read the HTTP chapter");
bool updated = tasks.MarkDone(taskId);

foreach (TaskItem task in tasks.GetAll())
{
    Console.WriteLine($"{task.Id}: {task.Title}, done: {task.IsDone}");
}
~~~

The class assigns IDs, trims titles, returns a new array snapshot, and reports whether an update found a task. The list exists only in memory and is lost when the process stops. Later chapters replace this temporary storage with a database.

## Chapter recap

- Use clear types, small methods, and validation at input boundaries.
- Classes group behavior and records describe data.
- Collections hold groups of values; nullable types represent missing values.
- Exceptions should be handled deliberately, not silently ignored.
- Async and await are important for I/O-bound web operations.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
