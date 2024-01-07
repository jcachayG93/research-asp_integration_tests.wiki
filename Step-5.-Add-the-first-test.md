To get a sense on how this works, lets add a simple test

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

