###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IEventHandler\<TEventArgs\> interface

An event handler used to subscribe to events. Similar to an [EventHandler\<_TEventArgs_\>](https://docs.microsoft.com/dotnet/api/system.eventhandler-1) delegate in .NET.

```typescript
interface IEventHandler<TEventArgs = void>
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context about the event.

### Methods
* **[handle](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler.handle)**: the method that handles the event.