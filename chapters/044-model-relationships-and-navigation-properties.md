# Chapter 044 - Model Relationships and Navigation Properties

Relational databases connect records with keys. EF Core models those connections as relationships between entity types. A foreign key stores the link, while navigation properties let C# code move from one entity to a related entity.

The three common relationship shapes are one-to-many, one-to-one, and many-to-many. Choose the shape from the real data rules, then configure and test it explicitly.

## One-to-many relationship

One course can contain many lessons, and each lesson belongs to one course. The lesson stores the foreign key:

~~~csharp
public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public ICollection<Lesson> Lessons { get; set; } = new List<Lesson>();
}

public sealed class Lesson
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public int CourseId { get; set; }
    public Course? Course { get; set; }
}
~~~

`CourseId` is the foreign key. `Lesson.Course` is a reference navigation to one parent, and `Course.Lessons` is a collection navigation to the children. EF Core can often infer this relationship by convention.

A required foreign key such as `int CourseId` means a lesson must have a course. A nullable foreign key such as `int? CourseId` can represent an optional relationship. Keep nullability aligned with the business rule.

## Configure the relationship explicitly

The Fluent API can make the foreign key and delete behavior clear:

~~~csharp
modelBuilder.Entity<Course>()
    .HasMany(course => course.Lessons)
    .WithOne(lesson => lesson.Course)
    .HasForeignKey(lesson => lesson.CourseId)
    .OnDelete(DeleteBehavior.Restrict);
~~~

`Restrict` prevents deleting a course while related lessons exist, subject to provider behavior. Other delete behaviors include cascade deletion or setting a nullable foreign key to null. Choose based on the meaning of the data. Never assume deleting a parent cannot affect child rows.

Database constraints remain important. They protect relationships even when writes come from another process or race with application validation.

## One-to-one relationship

A user may have one profile, and the profile belongs to one user. A dependent foreign key identifies its principal:

~~~csharp
public sealed class User
{
    public int Id { get; set; }
    public string DisplayName { get; set; } = "";
    public UserProfile? Profile { get; set; }
}

public sealed class UserProfile
{
    public int Id { get; set; }
    public string Biography { get; set; } = "";
    public int UserId { get; set; }
    public User User { get; set; } = null!;
}
~~~

Configure the one-to-one relation and unique foreign key:

~~~csharp
modelBuilder.Entity<User>()
    .HasOne(user => user.Profile)
    .WithOne(profile => profile.User)
    .HasForeignKey<UserProfile>(profile => profile.UserId);
~~~

The unique constraint on `UserId` prevents multiple profile rows for one user. Whether the relationship is required or optional should match the application rule and nullability.

## Many-to-many relationship

Many courses can include many tags, and each tag can be used on many courses. EF Core can model a direct many-to-many navigation:

~~~csharp
public sealed class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public ICollection<Tag> Tags { get; set; } = new List<Tag>();
}

public sealed class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}
~~~

EF Core creates a join table through migrations. If the relationship itself has data, such as when a tag was added or who assigned it, define an explicit join entity instead:

~~~csharp
public sealed class CourseTag
{
    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;
    public int TagId { get; set; }
    public Tag Tag { get; set; } = null!;
    public DateTime AddedAtUtc { get; set; }
}
~~~

Configure a composite key using both foreign keys. The join entity makes relationship-specific fields explicit and easier to validate.

## Load related data intentionally

A query can load related rows with `Include`:

~~~csharp
var course = await db.Courses
    .AsNoTracking()
    .Include(item => item.Lessons)
    .SingleOrDefaultAsync(item => item.Id == id, cancellationToken);
~~~

`Include` can be useful when a screen needs the related collection. It can also produce a large result, especially with multiple collections. Consider projection into a DTO:

~~~csharp
var summary = await db.Courses
    .Where(item => item.Id == id)
    .Select(item => new CourseDetails(
        item.Id,
        item.Title,
        item.Lessons.OrderBy(lesson => lesson.Title)
            .Select(lesson => lesson.Title)
            .ToList()))
    .SingleOrDefaultAsync(cancellationToken);
~~~

Projection selects the data the response requires. Avoid accidental lazy loading patterns that issue many queries while serializing a response. Inspect query count and payload size when relationships are large.

## Understand cascade behavior

Cascade delete means deleting a principal can delete its dependents. This can be correct for short-lived child data, but dangerous for records that need independent retention. Restrict or no-action behavior may be safer when deleting a parent should be blocked. Soft delete is a separate application design and does not automatically remove related rows.

Test deletion behavior against the actual database provider. Provider defaults and database constraints can affect what happens. A migration may alter foreign-key behavior, so review it carefully.

## Avoid serialization cycles

Bidirectional navigation properties can form a cycle: a course contains lessons, and each lesson points back to the course. Returning entities directly as JSON can create a cycle or huge nested output. Use a DTO designed for the response instead of relying on serializer settings to hide an unclear API shape.

## Exercises with answers

1. **What does a foreign key represent?**
   Answer: A reference from one database row to a related row, often in another table.

2. **In a one-to-many course and lesson relationship, where is the foreign key commonly stored?**
   Answer: On the many side, in the `Lesson` row.

3. **What does a collection navigation represent?**
   Answer: A set of related entities, such as the lessons belonging to one course.

4. **When should a many-to-many relationship use an explicit join entity?**
   Answer: When the relationship itself has fields or behavior, such as an added date.

5. **What risk comes from cascade deleting a parent?**
   Answer: Related child data can be deleted automatically, possibly more than intended.

6. **Why avoid returning entities with both directions of navigation to an API?**
   Answer: They can create serialization cycles, large payloads, and expose internal model details.

7. **What does `Include` do?**
   Answer: It requests related data as part of an EF Core query.

## Solved coding challenge: model clubs and members

One club can have many members. Each member must belong to one club. Configure the foreign key and prevent deleting a club while members remain.

~~~csharp
public sealed class Club
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public ICollection<Member> Members { get; set; } = new List<Member>();
}

public sealed class Member
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int ClubId { get; set; }
    public Club Club { get; set; } = null!;
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Club>()
        .HasMany(club => club.Members)
        .WithOne(member => member.Club)
        .HasForeignKey(member => member.ClubId)
        .IsRequired()
        .OnDelete(DeleteBehavior.Restrict);
}
~~~

Create a migration after adding these types and configuration. The application must also handle the case where a club cannot be deleted because members remain.

**Why this is a solution:** the foreign key is explicit and required, navigation properties describe both directions, and delete behavior prevents accidental removal of member data.

## Chapter recap

- Foreign keys represent database relationships; navigation properties make them accessible in C#.
- Configure required versus optional links to match the business rule.
- Use join entities when a relationship has its own data.
- Load only the related data a screen needs and avoid serialization cycles.
- Choose cascade behavior intentionally and test it against the real provider.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
