###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IEvent\<TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) / subscribe method

Subscribes the given ``eventHandler`` to the event.

```typescript
subscribe(eventHandler: IEventHandler<TEventArgs>): void
```

### Parameters
* **eventHandler**: [IEventHandler\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler), an event handler that gets notified when the event is raised.