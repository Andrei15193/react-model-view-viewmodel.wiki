###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IEventHandler\<TSubject, TEventArgs\> interface

An event handler used to subscribe to events. Similar to an EventHandler delegate in .NET.

```ts
interface IEventHandler<TSubject, TEventArgs = void>
```

Source reference: [`src/events/IEventHandler.ts:6`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/IEventHandler.ts#L6).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TEventArgs** - Optional, the type of the event context containing additional information about the event.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Methods

* **[handle](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler.handle)** - The method that handles the event.