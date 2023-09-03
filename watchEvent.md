###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / watchEvent\<TEventArgs\> hook

----

### DEPRECATED!

In future versions this hook will be removed, switch to [useEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useEvent).

----

Watches the event for changes, whenever the event is raised the callback will be invoked. The callback is not part of the hook dependencies, only the event is.

```typescript
function watchEvent<TEventArgs>(event: IEvent<TEventArgs>, handler: EventHandler<TEventArgs>, deps?: DependencyList): void
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context when notifying subscribers.

### Parameters
* **event**: [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TEventArgs_\>, the event to watch.
* **handler**: [EventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventHandler)\<_TEventArgs_\>, the callback that handles the event.
* **deps**: _DependencyList_, optional, additional dependencies along side the event.