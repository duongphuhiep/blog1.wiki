
In this article I will use the following terms:
* The "sender-side" is where we send the request and try to get back the response.
* The "consumer-side" is where the request received and handled (or consumed) then the response is computed.

# MediatR basic usages

* Request-Reply (consumer)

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

* Message Broadcast (consumer)

```C#
public class MyNotif : INotification {..}

class Consumer: INotificationHandler<MyNotif>
{
    public async Task Handle(MyNotif input, CancellationToken cancellationToken) 
    {
        return new MyResponse();
    }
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

class MyCommandConsumer: IConsumer<MyCommand> 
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
  * MediatR: you sent 1 `TRequest` and get back only 1 `TResponse`
  * MassTransit: you sent 1 `TRequest` and get back multiple `TResponse1`, `TResponse2`.. 
  * MediatR: if the request is consumed by any consumer (the consumer codes is executed) then the sender-side will surely got a response
  * MassTransit: the request might be consumed (the consumer codes is executed) but the consumer "forget" to publish the response so the sender-side will get a `TimeOut`.
  * If there is multiple `Consumer1`, `Consumer2`
    * MediatR: the DI framework choose 1 Consumer to be executed.
    * MassTransit: All the Consumer are executed the first response coming out is taken.

* In case Message broadcast to multiple `Consumer1`, `Consumer2`
  * MediatR: if one of the Consumer crash then the sender side crash
  * MassTransit: just broadcast `MyCommand`, and don't care if some Consumers crashed.

# Personal impression

* MassTransit mediator: flexible, but more complexe
* MediatR: small + simple


