###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IPropertiesChangedEvent\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEvent) / subscribe method

Subscribes the given eventHandler to the event.

```ts
subscribe<TEventHandler extends IPropertiesChangedEventHandler<T>>(
  eventHandler: TEventHandler
): void
```

Source reference: [`src/viewModels/IPropertiesChangedEvent.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/IPropertiesChangedEvent.ts#L13).

### Generic Parameters

* **TEventHandler**

  Type constraints: [IPropertiesChangedEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEventHandler)\<_T_\>.

### Parameters

* **eventHandler**: _TEventHandler_  
An event handler that gets notified when the event is raised.