This class will provide features needed for the tests.

- Creates an instance of the CustomApplicationFactory.
- Creates and exposes an instance of HttpClient configured to talk with the system under test (the ExampleApi running in process)
- Implements IDisposable so I can perform cleaning actions when a test ends.
- Provides a constant we can use to Enable/Disable all integration tests in a single place.

**More advanced features to be added later in this Wiki**

**in ExampleApi.e2e.tests /TestCommon/IntegrationTestsBase.cs**
```csharp
 
public abstract class IntegrationTestsBase : IDisposable
{
    /*
     * This is a mechanism to easily skip/run integration tests.
     * To Skip, COMMENT the first line, UNCOMMENT the second one.
     * To Run, UNCOMMENT the first line, COMMENT the second one.
     * If you look at the tests, they have the Fact attribute like this: 
     * [Fact(Skip = IntegrationTestsBase.SKIP_INTEGRATION_TESTS)]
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


