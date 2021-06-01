###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IEvent\<TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) / unsubscribe method

Unsubscribes the given ``eventHandler`` to the event. The exact same object that was used to subscribe to the event must be passed as well.

```typescript
unsubscribe(eventHandler: IEventHandler<TEventArgs>): void
```

### Parameters
* **eventHandler**: [IEventHandler\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler), the event handler that was previously subscribed to the event.