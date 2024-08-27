## What is service locator - the anti-pattern?

```
class Toto {
  ctor(IServiceProvider s)
}
```

=> depend directly on the ServiceProvider and use it to resolve the required Dependency

Source: <https://medium.com/volosoft/asp-net-core-dependency-injection-best-practices-tips-tricks-c6e9c67f9d96>

## MultiTenant DI

<https://github.com/duongphuhiep/AsyncInjectionTutorial/blob/master/SampleApi.AsyncInjection/README.md>

## Compare DI frameworks Aug 2024

My choice: **DryIoc**

* Fairly popular
* Active development: lot of commits (total commit, and recent commits)
* All documentation's codes is runnable tests codes => feels very reliable.

![image](https://github.com/user-attachments/assets/c2325986-341b-4c15-853e-f1d817208a8f)
![image](https://github.com/user-attachments/assets/c6501536-c2f2-470c-8740-2eaa1d3642c7)
![image](https://github.com/user-attachments/assets/5907e7bd-6af5-47c3-8405-10f5d8176e8d)
![image](https://github.com/user-attachments/assets/5916b151-23e4-4f08-bf85-ba4262532853)
![image](https://github.com/user-attachments/assets/9312b9fa-7ce6-4fe0-ab40-91c29dd35771)
![image](https://github.com/user-attachments/assets/8448ee2e-40a5-447b-8f1a-b92a2f75fc87)

Ninject

![image](https://github.com/user-attachments/assets/4cb010e5-a544-456d-82f6-48b8f31cf34f)

SimpleInjector

![image](https://github.com/user-attachments/assets/29a974f2-93fd-4b42-9413-12a0cdf4cb54)

DryIoc

![image](https://github.com/user-attachments/assets/24f3efa4-25e7-4652-8f9e-9ca3db90b8d8)

LightInject

![image](https://github.com/user-attachments/assets/65e61953-f1e1-4e9b-b515-65aa549296fd)

StashBox

![image](https://github.com/user-attachments/assets/a4e17510-caea-4491-906a-e74a6e6dc584)

### Support for Property injection

[Autofac:](https://autofac.readthedocs.io/en/latest/register/prop-method-injection.html#property-injection)

```c#
builder.Register(c => new A { B = c.Resolve<B>() });
```

[Ninject:](https://github.com/ninject/Ninject/wiki/Injection-Patterns#property-setter-injection) (15 ans, no new commit since 2 years, 80 issues)

```c#
class Samurai 
{    
    [Inject]
    public IWeapon Weapon { get; set; }
}
```

[Simpleinjector](https://docs.simpleinjector.org/en/latest/advanced.html#property-injection) (15 ans / 2259 commits / 27 issues)

```c#
container.RegisterInitializer<HandlerBase>(handlerToInitialize => {
    handlerToInitialize.ExecuteAsynchronously = true;
});
```

Or

```c#
class ImportPropertySelectionBehavior : IPropertySelectionBehavior
{
    public bool SelectProperty(Type implementationType, PropertyInfo prop) =>
        prop.GetCustomAttributes(typeof(ImportAttribute)).Any();
}
container.Options.PropertySelectionBehavior = new ImportPropertySelectionBehavior();
```

[LightInject](https://github.com/seesharper/lightinject/?tab=readme-ov-file#property-injection) (13ans /  990 commits / 80 issues)

```c#
container.RegisterPropertyDependency<IBar>((factory, propertyInfo) => new Bar());
```

[Dryloc](https://stackoverflow.com/questions/36900996/dryioc-container-configuration-for-property-injection) (11 ans/ 4754 commits) doc is unsearchable (cs2md)! Very active development

```c#
var ws = c.Resolve<IWidgetService>();
c.InjectPropertiesAndFields(ws);
```
Or
```c#
c.Register<IWidgetService, WidgetService>(Reuse.Singleton, 
     made: PropertiesAndFields.Of.Name("WidgetRepository"));
```
or strongly typed:
```c#
c.Register<IWidgetService, WidgetService>(
    Made.Of(() => new WidgetService { WidgetRepository = Arg.Of<IWidgetRepository>() }),
    Reuse.Singleton);
```

[Stashbox](https://z4kn4fein.github.io/stashbox/docs/configuration/registration-configuration#property--field-injection) good docs, Very active development

```c#
options.WithAutoMemberInjection(
    Rules.AutoMemberInjectionRules.PropertiesWithPublicSetter)
```


