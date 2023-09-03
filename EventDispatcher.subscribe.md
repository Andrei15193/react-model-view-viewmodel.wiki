###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [EventDispatcher\<TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) / subscribe method

Subscribes the given ``eventHandler`` to the event.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public subscribe(eventHandler: IEventHandler<TEventArgs>): void
```

### Parameters
* **eventHandler**: [IEventHandler\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler), an event handler that gets notified when the event is raised.