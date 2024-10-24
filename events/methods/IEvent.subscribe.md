###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IEvent\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) / subscribe method

Subscribes the given eventHandler to the event.

```ts
subscribe<TEventHandler extends IEventHandler<TSubject, TEventArgs>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/events/IEvent.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/IEvent.ts#L13).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, _TEventArgs_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
An event handler that gets notified when the event is raised.