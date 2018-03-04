If you're on this page the chances are you are trying to do something that SqlRepo does not support yet or is not fully documented. How disappointing! If you have the technical ability we would love for you to look at adding the missing functionality through a pull request, or create a new issue so we can discuss adding it.

**We always recommend using the IRepositoryFactory to create your SQL statements.**

However, if that is not possible, you can still use our data mapper with your IConnection and IDataReader.

```csharp
IEntityMapper entityMapper = new DataReaderEntityMapper();

using (var sqlConnection = new SqlConnection(ConnectionString.Value))
{
     sqlConnection.Open();

     var sqlCommand = new SqlCommand("SELECT TOP(1) * FROM BenchmarkEntity");
     sqlCommand.Connection = sqlConnection;

     var entity = entityMapper.Map<BenchmarkEntity>(sqlCommand.ExecuteReader());
}
```
