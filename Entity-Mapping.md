NB: The feature documented in this page is only available in version 3, which will be released as soon as the pending pull request has been approved by all maintainers.  There are a lot of changes to review so it may take a short while so be patient.  In the mean time feel free to comment on what you see here.

## Entity Mapping
In the first versions of SqlRepo we only mapped value typed members of entities based on member names.  This meant that you had to make sure column names in the result set matched the property and field names of the target entity.  It also meant that you had to execute separate queries to populate reference members and collections.

From v3 you can use testable Entity Mapping Profiles to override the default behaviour, which remains as before through the DefaultEntityMappingProfile that is used if you do nothing to change it.  It was important to maintain backward compatibility so we provide this default profile.

### Using an Entity Mapping Profile
Before we get into the complexities of creating Entity Mapping Profiles, we will look at how you use them.

Entity Mapping Profiles can only be used with the following types as they are the only ones that return entities on execution
* SelectStatement
* InsertStatement
* ExecuteQueryProcedureStatement
* ExecuteQuerySqlStatement

Each of these types implements a UsingMappingProfile method that takes an instance of IEntityMappingProfile.  The following snippet shows how you would apply this to a SelectStatement:

```csharp
var repository = this.repositoryFactory.Create<Todo>();
var selectStatement = repository.Query();
var entityMappingProfile = new EntityMappingProfile<ToDo>();

/// statement and profile configuration omitted for brevity

var result = selectStatement.UsingMappingProfile(entityMappingProfile)
                            .Go();
```

Other than the method you use to create the statement to be executed from a Repository, using an Entity Mapping Profile is identical for the four statement types mentioned.

### Creating Entity Mapping Profiles
An Entity Mapping Profile is a generic object that allows you to configure how an IEntityMapper should map the data set retrieved from a database into your entity types.  Whilst you can simply create an instance using the constructor directly like this:

```csharp
var entityMappingProfile = new EntityMappingProfile<ToDo>();
```
We recommend injecting IEntityMappingProfileFactory into your services and components to support mocking and testing.  In this case you create your profile like this:

```csharp
var entityMappingProfile = this.entityMappingProfileFactory.Create<ToDo>();
```

Once you have an Entity Mapping Profile instance you have a fluent interface that allows you to configure how the data columns in a data set should be mapped to members of your entities.  For members of the entity that are typed using the primitive types you can map by Column Name or Column Index.  For reference types or collections you provide a separate Entity Mapping Profile.  Through this "nesting" of Entity Mapping Profiles you can map the most complex entity graphs.  Lets look at some examples.

Assuming we have the following types:

```csharp
public enum Gender
{
  Male,
  Female
}

public class Address
{
  public string Line1 { get; set; }
  public string Line2 { get; set; }
  public string PostCode { get; set; }
  public string Region { get; set; }
  public string Town { get; set; }
}

public class Location
{
  public double Latitude { get; set; }
  public double Longitude { get; set; }
  public string Town { get; set; }
}

public class Person
{
  public IEnumerable<Person> Children { get; set; }
  public DateTime DateOfBirth { get; set; }
  public Address[] Addresses { get; set; }
  public Gender Gender { get; set; }
  public int Id { get; set; }
  public Location Location { get; set; }
  public string Name { get; set; }
}

```

