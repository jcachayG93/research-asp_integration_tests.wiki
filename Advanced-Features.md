Not included in this demo, but these are things we can do:

# Set the environment
**In ExampleApi.e2e.tests.csproj /TestCommon/CustomApplicationFactory.cs**
```csharp
protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("development"); // <-- sets the environment
        Environment.SetEnvironmentVariable("ConnectionStrings__AppConnectionString", _connectionString);
    }
```

# Set a connection string for a database
**In ExampleApi.e2e.tests.csproj /TestCommon/CustomApplicationFactory.cs**

```csharp
protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        Environment.SetEnvironmentVariable("ConnectionStrings__AppConnectionString", "[some connection string here]");
    }
```

# Reset the database before each tests and Delete it after each test
**In ExampleApi.e2e.tests.csproj /TestCommon/IntegrationTestsBase.cs**
```csharp 
 protected IntegrationTestsBase()
    {
        // ... 
        // In this example, I am using Ef Core as ORM.
        using var scope = GetService(out AppDbContext dbContext);
        dbContext!.Database.EnsureDeleted();
        dbContext.Database.Migrate();
        
    }
// ...
 public void Dispose()
    {
        // Drops the database after each test
        using var scope = GetService(out AppDbContext dbContext);
        dbContext!.Database.EnsureDeleted();
    }
```