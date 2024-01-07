To get a sense of how this works, let's add a simple test

**In ExampleApi.e2e.tests.csproj /Controllers/ApplicationControllerTests.cs**
```csharp
[Collection("Sequential")]
public class ApplicationControllerTests : IntegrationTestsBase
{
    [Fact(Skip = IntegrationTestsBase.SKIP_INTEGRATION_TESTS)]
    public async Task CanPing()
    {
        // ************ ARRANGE ************

        var ep = "api/ping";

        // ************ ACT ****************

        var response = await Client.GetAsync(ep);
        
        // ************ ASSERT *************
        
        Assert.True(response.IsSuccessStatusCode);

        var responseContent = await response.Content.ReadAsStringAsync();
        
        Assert.Equal("Pong", responseContent);
    }
}
```
Run the test, it should pass **(IT WOTRKS IN MY MACHINE!)**

Look, what is happening here, is both the API and the Test are running in process. This offers many advantages:
1. We can use Breakpoints.
2. Run fast with the IDE Test runner.
2. We can run the tests in a deployment Pipeline, but in case you use a real database for testing as I do, you will need to provide access to that database within the Pipeline.

Pay attention to the following:

## All Integration tests run sequentially.

This forces all tests to run sequentially. XUnit runs all tests in a single collection sequentially, so we will decorate all integration tests
with the same key: "Sequential" (or anything you want, what matters is that is the same value for all tests)

We must run this sequentially because, in most cases, we will reset the database before each test.

```csharp
[Collection("Sequential")]
public class ApplicationControllerTests : IntegrationTestsBase
```

## Test can be turned on/off
As explained in the previous section.
```csharp
[Fact(Skip = IntegrationTestsBase.SKIP_INTEGRATION_TESTS)]
    public async Task CanPing()
```