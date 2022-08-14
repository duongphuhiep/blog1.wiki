# Mediator Pattern

in this example 
* if we request `Input1` to the mediator then both the `Consumer12` and `Consumer13` will be called, and we take the first response coming out of these two.
* `Consumer21` required a `IRequestClient<Input1>` so `cfg.AddRequestClient<Input1>()` will make it available in the DI Container.

```C#
//we want to validate the DI graph on startup
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateOnBuild = true;
    o.ValidateScopes = true;
});
builder.Services.AddMediator(cfg =>
{
    cfg.AddConsumers(typeof(Consumer12).Assembly); //add all the consumers in the assembly to the DI graph
    cfg.AddRequestClient<Input1>(); //add `IRequestClient<Input1>` to the DI graph
    cfg.AddRequestClient<Input2>(); //add `IRequestClient<Input2>` to the DI graph
});


public class Consumer13 : IConsumer<Input1>
{
    public async Task Consume(ConsumeContext<Input1> context){...}
}

public class Consumer12 : IConsumer<Input1>
{
    public async Task Consume(ConsumeContext<Input1> context){...}
}

public class Consumer21 : IConsumer<Input2>
{
    public Consumer21(IRequestClient<Input1> requestClient12){...}
    public async Task Consume(ConsumeContext<Input2> context){...}
}
```


# What outbox solves?

https://docs.particular.net/nservicebus/outbox/

![image](https://user-images.githubusercontent.com/1638594/183828141-8fd52cdf-8534-4889-9337-42ebb452761c.png)

Sample MassTransit outbox

https://www.youtube.com/watch?v=3TjGnmLno_A

https://github.com/MassTransit/Sample-Outbox