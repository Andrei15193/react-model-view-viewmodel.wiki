###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IEvent\<TSubject, TEventArgs\> interface

Represents an event to which objects can subscribe and unsubscribe from. Similar to an event in .NET.

```ts
interface IEvent<TSubject, TEventArgs = void>
```

Source reference: [`src/events/IEvent.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/IEvent.ts#L8).

### Generic Parameters

* **TSubject** - Optional, the type of object that raises the event.

* **TEventArgs** - Optional, the type of the event context containing additional information about the event.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Methods

* **[subscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent.subscribe)** - Subscribes the given eventHandler to the event.
* **[unsubscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent.unsubscribe)** - Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.

### Implementations

* [EventDispatcher\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher)