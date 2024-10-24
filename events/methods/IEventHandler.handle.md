###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IEventHandler\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler) / handle method

The method that handles the event.

```ts
handle(
  subject: TSubject,
  args: TEventArgs
): void
```

Source reference: [`src/events/IEventHandler.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/IEventHandler.ts#L12).

### Parameters

* **subject**: _TSubject_  
The object that raised the event.

* **args**: _TEventArgs_  
A set of arguments that provide context for the event.