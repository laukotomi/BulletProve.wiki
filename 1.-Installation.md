1. In Visual Studio create _New > Project > xUnit Test Project_.
2. Add your web application to be tested as a project reference to the test project.
3. Open the .csproj file of the new test project and set SDK to _Microsoft.NET.Sdk.Web_ in the first line and save the file.
4. In NuGet Package Manager update all packages to the latest version in the new project.
5. Add package _Microsoft.AspNetCore.Mvc.Testing_.
6. Add BulletProve NuGets:
    * BulletProve.XUnit (required)
    * BulletProve.Http (optional)
    * BulletProve.EfCore (optional)
7. Create a file in the test project called _TestCollection.cs_ with the following content:

```
namespace BulletProve
{
    [Xunit.CollectionDefinition("Integration Tests")]
    public class IntegrationTestCollection : Xunit.ICollectionFixture<ServerManager>
    {
    }
}
```
8. If your project uses _GlobalUsings.cs_ then replace its content to this:
```
global using BulletProve;
global using FluentAssertions; // If you are using FluentAssertions library
global using System.Net; // For HTTP status codes
global using System.Threading.Tasks; // For tasks
global using Xunit.Abstractions; // BulletProve uses this
```
9. Create a base class for the tests called _TestBase.cs_ (note that _Startup_ is the Startup.cs class of the web application to be tested):
```
    public abstract class TestBase : TestClass
    {
        protected const string DefaultServerName = "Default";
        protected IServerScope Server { get; private set; }

        protected TestBase(ServerManager serverManager, ITestOutputHelper output)
            : base(serverManager, output)
        {
        }

        protected override void RegisterServers(IServerRegistrator serverRegistrator)
        {
            serverRegistrator.RegisterServer<Startup>(DefaultServerName, config =>
            {
                // Configuration to be done.
            });
        }

        public override async Task InitializeAsync()
        {
            await base.InitializeAsync();
            Server = await GetServerAsync(DefaultServerName);
        }
    }
```