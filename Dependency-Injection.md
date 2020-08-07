# What is service locator - the anti-pattern?

```
class Toto {
  ctor(IServiceProvider s)
}
```

=> depend directly on the ServiceProvider and use it to resolve the required Dependency

Source: https://medium.com/volosoft/asp-net-core-dependency-injection-best-practices-tips-tricks-c6e9c67f9d96

# MultiTenant DI with IServiceProviderFactory

https://benfoster.io/blog/asp-net-core-dependency-injection-multi-tenant/
```
                IGlobalSecurityContextProvider globalSecurityContextProvider = new GlobalSecurityContextProvider();

                IServiceProviderFactory<IServiceCollection> serviceProviderFactory = new DefaultServiceProviderFactory();
                
                IServiceCollection baseServiceCollection = new ServiceCollection();
                baseServiceCollection.AddSingleton(globalSecurityContextProvider);
                baseServiceCollection.AddSingleton(typeof(IWalletRepository), typeof(WalletRepository));
                baseServiceCollection.AddSingleton(typeof(IWalletService), typeof(WalletService));
                {
                    IServiceCollection serviceCollection = serviceProviderFactory.CreateBuilder(baseServiceCollection);
                    serviceCollection.AddSingleton(typeof(IConnectionString), new ConnectionString("hiep"));
                    IServiceProvider serviceProvider = serviceProviderFactory.CreateServiceProvider(serviceCollection);

                    serviceProvider.GetService<IWalletService>().LockAmount(); // the connectionString is "hiep"
                    serviceProvider.GetService<IWalletService>().LockAmount(); // the connectionString is "hiep"
                }
                baseServiceCollection.AddSingleton(typeof(IWalletService), typeof(WalletService));
                {
                    IServiceCollection serviceCollection = serviceProviderFactory.CreateBuilder(baseServiceCollection);
                    serviceCollection.AddSingleton(typeof(IConnectionString), new ConnectionString("nhu"));
                    IServiceProvider serviceProvider = serviceProviderFactory.CreateServiceProvider(serviceCollection);

                    serviceProvider.GetService<IWalletService>().LockAmount(); // the connectionString is "nhu"
                    serviceProvider.GetService<IWalletService>().LockAmount(); // the connectionString is "nhu"
                }
```