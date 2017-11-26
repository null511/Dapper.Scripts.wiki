_**Dapper.Scripts**_ is an extension of **[Dapper](https://github.com/StackExchange/Dapper)** which binds a database connection to a collection of SQL scripts.

#### Adding SQL Scripts
- [From Assembly](Add-From-Assembly)
- [From Directory](Add-From-Directory)
- [From File](Add-From-File)

### Examples
It is common to see developers put SQL code directly within C# code using strings. While this works fine, we lose syntax highlighting, intellisense, and code readability.

```c#
var dog = connection.Query<Dog>("select Age = @Age, Id = @Id", new { Age = (int?)null, Id = guid });
```

By storing our SQL in separate files, we gain the built-in utilities offered by Visual Studio.

```c#
// C#
var dog = connection.Query<Dog>("SelectDog.sql", new { Age = (int?)null, Id = guid });
```

```sql
-- SQL
select
    Age = @Age,
    Id = @Id
```
