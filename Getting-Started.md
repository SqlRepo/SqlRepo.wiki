In this section we will run through a simple scenario to execute a query against your database and retrieve the results.  The full set of CRUD operations available with SqlRepo will be covered in full detail as separate pages in the Wiki.

So the first thing you need to do is install the correct implementation of SqlRepo for your platform.
```
    Install-Package SqlRepo.SqlServer
```

The starting point for working with SqlRepo is a Repository Factory.  You could of course instantiate one yourself something like this

```csharp
    var repositoryFactory = new RepositoryFactory();
```

However you are more likely to use IoC and inject the factory (aren't you?) something like this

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
         repository.Query()
    }
}
```

