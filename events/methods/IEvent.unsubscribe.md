###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IEvent\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) / unsubscribe method

Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.

```ts
unsubscribe<TEventHandler extends IEventHandler<TSubject, TEventArgs>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/events/IEvent.ts:19`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/IEvent.ts#L19).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, _TEventArgs_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
The event handler that was previously subscribed to the event.