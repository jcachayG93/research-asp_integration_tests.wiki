## 1. Add a new project
1. Add a new Unit Test project with XUnit type (ExampleApi.e2e.tests.csproj)
2. Add a reference to the project being tested: ExampleApi.csproj
3. Add this package:
> Microsoft.AspNetCore.Mvc.Testing

**This is how the ExampleApi.e2e.Tests.csproj file looks after following the steps above.**
```
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <TargetFramework>net8.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>

        <IsPackable>false</IsPackable>
        <IsTestProject>true</IsTestProject>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
        <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.6.0" />
        <PackageReference Include="xunit" Version="2.4.2" />
        <PackageReference Include="xunit.runner.visualstudio" Version="2.4.5">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
        <PackageReference Include="coverlet.collector" Version="6.0.0">
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
            <PrivateAssets>all</PrivateAssets>
        </PackageReference>
    </ItemGroup>

    <ItemGroup>
      <ProjectReference Include="..\ExampleApi\ExampleApi.csproj" />
    </ItemGroup>

</Project>

```

## 2. Expose the Program.cs class in the project being tested
In **ExampleApi/Program.cs, at the end**
```
public partial class Program
{}
```

This exposes the Program (which in Net 8 uses Top Level Statements) as a class so we can use it in the test project.

## 3. Create a Custom Application Factory
You could just use the WebApplicationFactory<TProgram> directly but having a custom implementation allows for more powerful features.

**In ExampleApi.e2e.tests /TestCommon/CustomApplicationFactory.cs**
```
public class CustomApplicationFactory
: WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        // This is were we can do more advanced things like:
        /*
         * Get services from the DI Container
         * Set environments
         * Set environment variables
         * Etc.
         */
        base.ConfigureWebHost(builder);
    }
}
```

## 4. Create an Integration tests base class
This class will provide features needed by the tests.

- Creates an instance of the CustomApplicationFactory.
- Creates and exposes an instance of HttpClient configured to talk with the system under test (the ExampleApi)
- Implements IDisposable so I can perform cleaning actions when a test ends.
- Provides a constant we can use to Enable/Disable all integration tests in a single place.

**in ExampleApi.e2e.tests /TestCommon/IntegrationTestsBase.cs**
```
 
public abstract class IntegrationTestsBase : IDisposable
{
    /*
     * This is a mechanism to easily skip/run integration tests.
     * To Skip, COMMENT the first line, UNCOMMENT the second one.
     * To Run, UNCOMMENT the first line, COMMENT the second one.
     * If you look at the tests, they have the Fact attribute like this: [Fact(Skip = IntegrationTestsBase.SKIP_INTEGRATION_TESTS)]
     */
    public const string? SKIP_INTEGRATION_TESTS = null;
    //public const string? SKIP_INTEGRATION_TESTS = "Integration tests are off.";

    private readonly CustomApplicationFactory _applicationFactory;

    public HttpClient Client { get; }

    protected IntegrationTestsBase()
    {
        _applicationFactory = new CustomApplicationFactory();

        Client = _applicationFactory.CreateClient();
        
    }
    
    public void Dispose()
    {
        // In a real project, here I would drop or delete the database (so each test can start with a clean instance)
    }
}
```