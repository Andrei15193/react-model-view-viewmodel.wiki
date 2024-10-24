###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / EventDispatcher\<TSubject, TEventArgs\> class

A base implementation of an event. To avoid misuse, declare a private event of this type and expose it as an [`IEvent<TSubject, TEventArgs>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent).

Implements [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TSubject_, _TEventArgs_\>.

```ts
class EventDispatcher<TSubject, TEventArgs = void>
    implements IEvent<TSubject, TEventArgs>
```

Source reference: [`src/events/EventDispatcher.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/EventDispatcher.ts#L9).

### Generic Parameters

* **TSubject** - Optional, the type of object that raises the event.

* **TEventArgs** - Optional, the type of the event context containing additional information about the event.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher.constructor)** - Initializes a new instance of the [`EventDispatcher<TSubject, TEventArgs>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) class.

### Methods

* **[dispatch](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher.dispatch)** - Dispatches a notification to all subscribers.
* **[subscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher.subscribe)** - Subscribes the given eventHandler to the event.
* **[unsubscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher.unsubscribe)** - Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.

### Inheritance Hierarchy

* **EventDispatcher\<TSubject, TEventArgs\>**