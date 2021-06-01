Subscribes the given ``eventHandler`` to the event.

Declaring type: [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent).

```typescript
subscribe(eventHandler: IEventHandler<TEventArgs>): void;
```

### Parameters
* **eventHandler** - An event handler that gets notified when the event is raised.