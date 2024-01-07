Probably the main advantage of this testing method is we can write integration tests.

End-to-end tests will test the system from the outside, like the previous example.

Integration tests, on the other hand, are used to test parts of the system together.

In this example:
1. We will add a way to get a service instance from the DI Container.
2. We will add a test that creates an order, and then uses the **IRepostory** (from the DI Container) to assert a Shipment was created.

This way, the integration tests will cover:
1. The Controller
2. The Create Order feature
3. The Integration service that Creates a Shipment when an order is created
4. The Repository

But, it is excluding everything related to reading, so, in this example, we are "Slicing" the system to test a part of it.

## Add a method to get services

**In ExampleApi.e2d.test.cspoj /TestCommon/IntegrationTestsBase.cs**
Add the GetService method as in the example below

```csharp
using Microsoft.Extensions.DependencyInjection;

namespace ExampleApi.e2e.tests.TestCommon;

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
    
    /// <summary>
    /// Allows extracting a service from the DI Container
    /// </summary>
    protected IServiceScope GetService<TService>(out TService? service)
    {
        var scope = _applicationFactory.Services.CreateScope();

        service = scope.ServiceProvider.GetService<TService>();

        return scope;
    }
    
    public void Dispose()
    {
        // In a real project, here I would drop or delete the database (so each test can start with a clean instance)
    }
}
```

## Add a new test

```csharp
[Fact(Skip = IntegrationTestsBase.SKIP_INTEGRATION_TESTS)]
    public async Task WhenYouCreateAnOrder_ItAlsoCreatesAShipment()
    {
        // ************ ARRANGE ************

        var ep = "api/create-order";

        var payload = new CreateOrderCommand
        {
            OrderId = Guid.NewGuid()
        };

        // ************ ACT ****************

        var response = await Client.PostAsJsonAsync(ep, payload);
        
        // ************ ASSERT *************
        
        Assert.True(response.IsSuccessStatusCode);

        // Get the Repository so we can check if the Shipment was created in the database

        using var scope = GetService(out IRepository repository);

        var ordersFromDatabase = repository!.GetAll<Shipment>().ToArray();
        
        Assert.Equal(1, ordersFromDatabase.Length);

        Assert.Contains(ordersFromDatabase, x => x.ForOrderId == payload.OrderId);
    }
```
