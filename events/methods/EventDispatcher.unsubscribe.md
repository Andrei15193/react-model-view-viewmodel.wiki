###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [EventDispatcher\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) / unsubscribe method

Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.

```ts
public unsubscribe<TEventHandler extends IEventHandler<TSubject, TEventArgs>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/events/EventDispatcher.ts:29`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/EventDispatcher.ts#L29).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, _TEventArgs_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
The event handler that was previously subscribed to the event.