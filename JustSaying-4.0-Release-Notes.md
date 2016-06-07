# Updating JustSaying to 4.0


## Prefer IHandlerAsync over IHandler

This release introduces  [`IHandlerAsync`](https://github.com/justeat/JustSaying/blob/master/JustSaying.Messaging/MessageHandling/IHandlerAsync.cs) as an async version of [`IHandler`](https://github.com/justeat/JustSaying/blob/master/JustSaying.Messaging/MessageHandling/IHandler.cs), for handlers that perform one or more `await` statements. Async handlers will usually have a `Handle` method like this: `public async Task<bool> Handle(T message)`


You can use both interfaces at present. On the fluent interface, there are two overloads of `WithMessageHandler`:
* `WithMessageHandler<T>(IHandler<T> handler)` 
* ` WithMessageHandler<T>(IHandlerAsync<T> handler)`.

However, the first  overload just forwards to the second, after the `IHandler` instance is converted into `IHandlerAsync` using [`BlockingHandler`](https://github.com/justeat/JustSaying/blob/master/JustSaying.Messaging/MessageHandling/BlockingHandler.cs):
````csharp
 public IHaveFulfilledSubscriptionRequirements WithMessageHandler<T>(IHandler<T> handler) where T : Message
 {
     return WithMessageHandler(new BlockingHandler<T>(handler));
 }
 ````
 
Internal to JustSaying, only `IHandlerAsync` is used since this is the more general case.  

In a later release, `IHandler` will likely be obsoleted and then removed.  

### Converting to an async handler

Suppose you have a handler like this:

````csharp
 public class OrderCompletedMessageHandler : IHandler<OrderCompleted>
 {
        public bool Handle(OrderCompleted message)
        {
            // do some work in response to the message, but cannot "await"
            var order = orderApi.Get(message.OrderId).Result;

            localOrderRepo.SetOrderStatus(order, OrderStatus.Completed);

            return true;
        }
 }
```

We know that `.Result` and unawaited tasks are bad practice, but until now we had no other option. To take advantage of `async`, the handler becomes:

````csharp
 public class OrderCompletedMessageHandler : IHandlerAsync<OrderCompleted>
 {
        public async Task<bool> Handle(OrderCompleted message)
        {
            // do some work in response to the message, and now we can await
            var order = await orderApi.Get(message.OrderId);

            await localOrderRepo.SetOrderStatus(order, OrderStatus.Completed);

            return true;
        }
 }
```

If you have no async work to do at all, but want to use `IHandlerAsync`, you can do something similar to `BlockingHandler`:

````csharp
 public class OrderCompletedMessageHandler : IHandlerAsync<OrderCompleted>
 {
        public Task<bool> Handle(OrderCompleted message)
        {
            // do some sync work in response to the message
            var order = orderApi.Get(message.OrderId);

            localOrderRepo.SetOrderStatus(order, OrderStatus.Completed);

            return Task.FromResult(true);
        }
 }
```

### Handler resolvers

[A handler resolver is used to get handlers from an IoC container](https://github.com/justeat/JustSaying/blob/master/JustSaying/IHandlerResolver.cs). It needs to return instances of `IHandlerAsync` only. If you have both `IHandlerAsync` and `IHandler` then you return both by wrapping the `IHandler` in `BlockingHandler`, e.g.

````csharp
 public IEnumerable<IHandlerAsync<T>> ResolveHandlers<T>()
 {
     var proposedHandlers = _container.GetAllInstances<IHandlerAsync<T>>();
     var proposedBlockingHandlers = _container.GetAllInstances<IHandler<T>>()
         .Select(h => new BlockingHandler<T>(h));

     return proposedHandlers.Concat(proposedBlockingHandlers);
 }
````

See [this example](https://github.com/justeat/JustSaying/blob/master/JustSaying.IntegrationTests/WhenRegisteringHandlersViaResolver/StructureMapHandlerResolver.cs).



## Throttled message processing strategy

The constructor of the [Throttled Message Processing Strategy ](https://github.com/justeat/JustSaying/blob/master/JustSaying.Messaging/MessageProcessingStrategies/Throttled.cs) has been simplified. It is now:

````csharp
  public Throttled(int maxWorkers, IMessageMonitor messageMonitor)
or
  public Throttled(Func<int> maxWorkersProducer, IMessageMonitor messageMonitor)
````

It used to be:

````csharp
public Throttled(
     Func<int> maximumAllowedMesagesInFlightProducer, 
     int maximumBatchSize,
     IMessageMonitor messageMonitor)
````

For example

````csharp
int maxConcurrentMessages = ReadConcurrencySetting();
IMessageMonitor monitor = GetMessageMonitor();

IMessageProcessingStrategy  messageProcessingStrategy = new Throttled(() => maxConcurrentMessages, 10, monitor);
````

The problems with this are that
* in most cases, `maxConcurrentMessages` does not change after startup, so asking the caller to wrap it in a function is overhead. 
* `maximumBatchSize` is not relevant to this class - it is to do with getting messages from Amazon SQS, not processing them. It seems to be always set to 10 anyway. 

Here are the suggested replacements, from simplest to most complex.

1) Use the [`DefaultThrottledThroughput`](https://github.com/justeat/JustSaying/blob/master/JustSaying.Messaging/MessageProcessingStrategies/DefaultThrottledThroughput.cs) which will give you 8 message handlers per processor core. This is usually sufficient, and requires no further configuration even when changing target instance type. e.g.
````csharp
IMessageProcessingStrategy  messageProcessingStrategy = new DefaultThrottledThroughput(monitor);
````

2) Use `Throttled`, but simply specify a fixed concurrency level at startup. 
````csharp
int maxConcurrentMessages = 16;
IMessageProcessingStrategy  messageProcessingStrategy = new Throttled(maxConcurrentMessages, monitor);
````

3) Use `Throttled`, but calculate a fixed concurrency level at startup. 
````csharp
int maxConcurrentMessages =  Environment.ProcessorCount * 5;
IMessageProcessingStrategy  messageProcessingStrategy = new Throttled(maxConcurrentMessages, monitor);
````


4)  Use throttled, in the rare case where the concurrency level varies after startup.

````csharp
Func<int> calcConcurrency = () => someComplexMovingConcurrencyCalc();
IMessageProcessingStrategy  messageProcessingStrategy = new Throttled(calcConcurrency, monitor);
````

### Avoid MaximumThroughput 

The `MaximumThroughput` message processing strategy has been removed as it was not suitable for production use. If you want to do this, an equivalent strategy would be a Throttled message processing strategy with a very large `maxWorkers` value. i.e.

````csharp
IMessageProcessingStrategy  dangerouslyUnthrottled = new Throttled(1000, monitor);
````

But this is not recommended, as you may exhaust the thread pool when large numbers of messages are received at once.