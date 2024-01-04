The EfCore package is used to clean your database before every tests. To use the package you need to register it in the configuration action of the test server.

```
    config.AddBulletProveEfCore(efCore => efCore.CleanDatabase<AppDbContext, SeedDatabase>());
```

In its config action you can specify which database(s) you want to clean (1st generic parameter) and you can also specify a service to seed the database (2nd generic parameter, optional).

The seed service should inherit from _DatabaseSeeder_ and implement its _SeedAsync_ method. You can inject any service into your seeder class.

```
    public class SeedDatabase(
        AppDbContext dbContext,
        ITestLogger testLogger) : DatabaseSeeder(testLogger)
    {
        protected override async Task SeedAsync()
        {
            dbContext.Users.Add(new User
            {
                Username = "Admin",
                Password = "Pass"
            });

            await dbContext.SaveChangesAsync();
        }
    }

```
