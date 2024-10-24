###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [EventDispatcher\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) / dispatch method

Dispatches a notification to all subscribers.

```ts
public dispatch(
  subject: TSubject,
  args: TEventArgs
): void
```

Source reference: [`src/events/EventDispatcher.ts:40`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/EventDispatcher.ts#L40).

### Parameters

* **subject**: _TSubject_  
The object raising the event, generally the object which is exposing it.

* **args**: _TEventArgs_  
A set of arguments that provide context for the event.