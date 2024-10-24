###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IPropertiesChangedEvent\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEvent) / unsubscribe method

Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.

```ts
unsubscribe<TEventHandler extends IPropertiesChangedEventHandler<T>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/viewModels/IPropertiesChangedEvent.ts:19`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/IPropertiesChangedEvent.ts#L19).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IPropertiesChangedEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEventHandler)\<_T_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
The event handler that was previously subscribed to the event.