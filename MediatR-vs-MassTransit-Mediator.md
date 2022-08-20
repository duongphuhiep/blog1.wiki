# Why mediator?

* Separate the Presentation layer and the Application Business Logic. You actually put your Business Logic codes to a "Mediator Application", 
not to a "Web Application" or a "RabbitMQ" or a "Azure Service Bus" application.. The Business Logic codes depends on the Mediator framework instead of RabbitMQ or ASP.NET

* The Application codes will benefits from the Mediator framework: 
  * You can apply the Event Sourcing / CQS principe in the scope of your application.
  * You can also do some aspect-programming in the Middleware.

* If these benefits is not attractive enough (you don't need them) then No need to use Mediator.

In this article I will use the following terms:

* The "sender-side" is where we send the request and try to get back the response. Typicaly in the ASP web application sender are the Controllers.
* The "consumer-side" is where the requests are received and handled (or consumed) then return (a) response(s).

# MediatR basic usages

* Request-Reply

```C#
public class MyCommand : IRequest<MyResponse> {..}

class Consumer: IRequestHandler<MyCommand, MyResponse> 
{
    public async Task<MyResponse> Handle(MyCommand input, CancellationToken cancellationToken) 
    {
        MyResponse output = ...;
        return output;
    }
}
```

* Message Broadcast

```C#
public class MyNotif : INotification {..}

class Consumer: INotificationHandler<MyNotif>
{
    public async Task Handle(MyNotif input, CancellationToken cancellationToken) {...}
}
```

* On the sender-side:

```C#
mediator.Send(new MyCommand());
mediator.Publish(new MyNotif());
```

# MassTransit Mediator basic usages

There is no different between "Request/Reply" and "Message broadcast":
* The message is always broadcasted to all the consumers.
* If the sender wait for a response then we got "Request-Reply" communication
* If the sender don't wait for the response we got "Message broadcast" communication

```C#
public class MyCommand {..}

class Consumer: IConsumer<MyCommand> 
{
    public async Task Consume(Context context) 
    {
        MyCommand input = context.Message;
        context.Response(new MyResponse()); 
        context.Response(new MyError());
    }
}
```

On the sender side, we broadcast the request (Broadcast communication) and at the same time we can wait for the first response coming back (Request-Reply pattern)

* Request-Reply communication:

```C#
var requestClient = mediator.CreateRequestClient<MyCommand>()
requestClient.GetResponse<MyResponse, MyError>(new MyCommand());
if (response.Is(out Response<MyResponse> myResponse))
{
    // do something with myResponse
}
else if (response.Is(out Response<MyError> myError))
{
    // do something with myError
}
```

* Broadcast communication:

```C#
mediator.Publish(new MyCommand()); //don't care if the command is not consumed
//or
mediator.Send(new MyCommand()); //crash if the command is not consume by any consumer
```

# Diffrences

* MediatR: the input payload must to implement `IRequest` or `INotification` empty interface.
* MassTransit: the input payload is normal POCO class.
* In case request/reply communication 
  * The sender-side crash if the consumer crash.
  * MediatR: you sent 1 `TRequest` and get back only 1 `TResponse`, a request type is force attached to a response type. It means that if the request is consumed (the consumer codes is executed) then the sender-side will surely got a response in the declaration type.
  * MassTransit: you sent 1 `TRequest` and get back multiple `TResponse1`, `TResponse2`.. the consumer can respond anything.. It means that if the request is consumed (the consumer codes is executed) then 
    * the consumer might "forget" to publish the response => the sender-side will get a `TimeOut` after 30s of waiting
    * the consumer might publish a `TReponse3` while the sender is waiting for `TResponse1` or `TResponse2` => the sender-side will get a `TimeOut` after 30s of waiting
  * In case there are multiple `Consumer1`, `Consumer2` to handle a Request
    * MediatR: the DI framework choose 1 Consumer to be executed.
    * MassTransit: All the Consumers are executed, the Sender takes the first response coming out.

* In case Message broadcast to multiple `Consumer1`, `Consumer2`
  * MediatR: if one of the Consumer crash then the sender side crash
  * MassTransit: just broadcast `MyCommand`, and don't care if some Consumers crashed.

# Middleware MediatR

Straight-forward..

```C#
public class FooMiddleware<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(TRequest request, CancellationToken cancellationToken, RequestHandlerDelegate<TResponse> next)
    {
        Console.WriteLine($"Before calling request {typeof(TRequest).Name}");
        var response = await next(); //we can capture exceptions on Consumer here
        Console.WriteLine($"After getting response  {typeof(TResponse).Name}"); //we can manipulate the response computed by the Consumer
        return response;
    }
}
```

# Middleware MassTransit Mediator

```C#
public class FooMiddleware<T> : IFilter<ConsumeContext<T>> where T : class
{
    public async Task Send(ConsumeContext<T> context, IPipe<ConsumeContext<T>> next)
    {
        Console.WriteLine($"Before calling request");
        await next.Send(context); //we can capture exceptions on Consumer here
        Console.WriteLine($"After calling request"); //no idea if the consumer will response something
    }

    public void Probe(ProbeContext context) { }
}

```

Unlike MediatR, we don't have access to the "response" in the middleware codes (who knows if the consumers will give 1 response, 2 responses or no response). We don't evens know the type of the response because the consumer might `context.Response(Anything)`. So the "Consumer Context middlewares" could only
* Hook the start and the end of the Consumer codes
* Catching exception in the Consumer codes

In order to capture the "response" we will have to rely on the "Send Context middlewares". But these middlewares are invoked for both requests and responses (all the messages "incoming or ongoing" the mediator). So if you want to log the "requests" and "responses" then you will have to combine these 2 levels of middlewares like this 👯 (the `conversationId` help you to match multiple responses to a request)

```C#
public class LogTryCatchConsumeFilter<T> : IFilter<ConsumeContext<T>> where T : class
{
    public async Task Send(ConsumeContext<T> context, IPipe<ConsumeContext<T>> next)
    {
        _logger.LogInformation("REQUEST {Message} {ConversationId}", context.Message, context.ConversationId);
        try
        {
            await next.Send(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Consumer crashed {Message} {ConversationId}", context.Message, context.ConversationId);
            throw;
        }
    }

    public void Probe(ProbeContext context) { }
}

public class LogResponseSendFilter<T> : IFilter<SendContext<T>> where T : class
{
    public Task Send(SendContext<T> context, IPipe<SendContext<T>> next)
    {
        if (context.DestinationAddress?.LocalPath == "/response") //here we filter (out-going) response message, and ignore incoming message
        {
            _logger.LogInformation("RESPONSE {Message} {ConversationId}", context.Message, context.ConversationId);
        }

        return next.Send(context);
    }

    public void Probe(ProbeContext context) { }
}
```

# Testing

* A MediatR Consumer is just a normal function with 1 input + 1 output you won't have any problem to Unit test these functions.
* A MassTransit Consumer has 1 complicated input which is the `Context` and multiple Output with unknown type..

=> it is obvious that testing a MassTransit Consumer is much less straight forward!
You will have to do something like this:

```C#
//Arrange
MyCommand testPayload;
var callContext = Substitute.For<ConsumeContext<MyCommand>>();
callContext.Message.Returns(testPayload);

//Act
await Consumer.Consume(callContext);

//Assert multiple responses
callContext.Received(1).RespondAsync(Arg.Any<MyResponse>());
```
In order to make test "easier" you could wrap your head around the MassTransit "test harness". Basicly, this tool help you to monitor / assert everything coming in and out the MassTransit mediator.. You can evens monitor if a Consumer send (broadcast) requests to others Consumers in your test.

# A little benchmark

In case the Consumer do nothing, a MediatR request/reply is around 50 micro-second faster!

![image](https://user-images.githubusercontent.com/1638594/185703139-17af1ba4-964e-4158-94d3-411f7fd1212d.png)

So if the Consumer actually do something then the 50 micro-second faster becomes irrelevant

![image](https://user-images.githubusercontent.com/1638594/185706764-df324710-2ec9-4ac7-a957-cbd482c9158d.png)

# My personal evaluation

It is obvious that MassTransit is more advance and more complicated than MediatR. I expect that Masstransit Mediator can do anything that mediatR can, (but in a more complicated way). There are functionalities in MassTransit which are not existed in the MediatR implementation:
* Multiple Response
* Outbox 


//TODO add external reference link => at the moment readers can Google things themself