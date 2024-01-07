You could just use the WebApplicationFactory<TProgram> directly but having a custom implementation allows for more powerful features.

**In ExampleApi.e2e.tests /TestCommon/CustomApplicationFactory.cs**
```csharp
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