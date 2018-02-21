In this section we will run through a simple scenario to execute a query against your database and retrieve the results.  The full set of CRUD operations available with SqlRepo will be covered in full detail as separate pages in the Wiki.

We strongly recommend that SqlRepo components are provided/obtained through Dependency Injection and we provide a number of packages to help you get setup with this quickly and easily see [IoC](IoC.md) or [Installation](Installation.md) for more information.  However we do recognise that some may not be able or want to use Dependency Injection or just want to try SqlRepo out without all the prepartion.  We also provide a static/singleton wrapper for the RepositoryFactory, which is effectively the entry point for SqlRepo.

This guide assumes you are using Dependency Injection and that IRepositoryFactory is injected into our GettingStarted component.  For a similar example that does not rely on an Dependency Injection see [Static Factory](Static-Factory.md).

The starting point for working with SqlRepo is a Repository Factory (IRepositoryFactory), so our starting point looks something like this.

```csharp

using SqlRepo;

public class GettingStarted
{
    private IRepositoryFactory repositoryFactory;

    public GettingStarted(IRepositoryFactory repositoryFactory)
    {
        this.repositoryFactory = repositoryFactory;
    }

    ...
}
```

Now you have the factory you can use it to create a Repository for the entity of interest

```csharp

using SqlRepo;

public class GettingStarted
{
    private IRepositoryFactory repositoryFactory;

    public GettingStarted(IRepositoryFactory repositoryFactory)
    {
        this.repositoryFactory = repositoryFactory;
    }

    public void DoIt()
    {
         var repository = this.repositoryFactory.Create<ToDo>();
         ...
    }
}

```
So here we have created a repository that allows us to query the ToDo table in our database.

Now we want to get a list of ToDo items.

```csharp

using SqlRepo;

public class GettingStarted
{
    private IRepositoryFactory repositoryFactory;

    public GettingStarted(IRepositoryFactory repositoryFactory)
    {
        this.repositoryFactory = repositoryFactory;
    }

    public void DoIt()
    {
         var repository = this.repositoryFactory.Create<ToDo>();
         var results = repository.Query()
         .Go("MyConnectionString");
    }
}
```

Here we have used the 'Query' method of the repository to create a SelectCommand, which allows you to build an SQL statement using fluent methods.  Like the GO batch separator in T-SQL the Go (or GoAsync) method executes the statement and maps the results to entities.  In this case we have simply created the command and executed it passing the name of a connection string in our config file.  This generates and executes the following SQL stattement.

```sql

SELECT * FROM [dbo].[ToDo];

```

We all know it is not good practice to use 'SELECT *' except for testing or troubleshooting purposes (we do don't we?) so let's limit our query to specific columns.

```csharp

using SqlRepo;

public class GettingStarted
{
    private IRepositoryFactory repositoryFactory;

    public GettingStarted(IRepositoryFactory repositoryFactory)
    {
        this.repositoryFactory = repositoryFactory;
    }

    public void DoIt()
    {
         var repository = this.repositoryFactory.Create<ToDo>();
         var results = repository.Query()
         .Select(e => e.Id, e => e.Task, e => e.CreatedDate)
         .Go("MyConnectionString");
    }
}

```

Here we have specified three members of the ToDo entity that we are interested in using the Select(...) method.  The Select method can be called as above with a list of member expressions or individually for each member, the result is the same. This generates and executes the following SQL stattement.

```sql

SELECT [dbo].[ToDo].[Id], [dbo].[ToDo].[Task], [dbo].[ToDo].[CreatedDate]
FROM [dbo].[ToDo];

```

Note that we fully qualify columns (in fact we fully qualify everything), there are ways to override this by specifying aliases, but we will leave that for the more detailed documentation.

Chances are we are only interested in the ToDo items that are not completed so lets apply a filter to limit the results.

```csharp

using SqlRepo;

public class GettingStarted
{
    private IRepositoryFactory repositoryFactory;

    public GettingStarted(IRepositoryFactory repositoryFactory)
    {
        this.repositoryFactory = repositoryFactory;
    }

    public void DoIt()
    {
         var repository = this.repositoryFactory.Create<ToDo>();
         var results = repository.Query()
         .Select(e => e.Id, e => e.Task, e => e.CreatedDate)
         .Where(e => e.IsCompleted == false)
         .Go("MyConnectionString");
    }
}

```
We have applied the filter using the Where method.  .  This generates and executes the following SQL stattement.

```sql

SELECT [dbo].[ToDo].[Id], [dbo].[ToDo].[Task], [dbo].[ToDo].[CreatedDate]
FROM [dbo].[ToDo]
WHERE [dbo].[ToDo].[IsCompleted] = 0;

```

So there you have it a quick introduction to the basics of querying data with SqlRepo.  This simple example assume your database and entity model use the same naming convention.  We developed SqlRepo as we were working on a green field project so for us this was the case.  However we realised it may not be so there are ways to specify table and columns names as you use the commands to build your SQL statements and we will cover them in the more detailed documentation.

Until we complete the documentation we strongly recommend you take a look at the unit tests, you will find many examples of using the various components and the generated SQL that is executed in each case.