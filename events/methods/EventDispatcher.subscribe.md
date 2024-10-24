###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [EventDispatcher\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) / subscribe method

Subscribes the given eventHandler to the event.

```ts
public subscribe<TEventHandler extends IEventHandler<TSubject, TEventArgs>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/events/EventDispatcher.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/EventDispatcher.ts#L20).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, _TEventArgs_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
An event handler that gets notified when the event is raised.