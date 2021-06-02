###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IEvent\<TEventArgs\> interface

Represents an event to which objects can subscribe and unsubscribe from. Similar to an event in .NET.

```typescript
interface IEvent<TEventArgs = void>
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context when notifying subscribers.

### Methods
* **[subscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent.subscribe)**: subscribes the given ``eventHandler`` to the event.
* **[unsubscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent.unsubscribe)**: unsubscribes the given ``eventHandler`` to the event. The exact same object that was used to subscribe to the event must be passed as well.