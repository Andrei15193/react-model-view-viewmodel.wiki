###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / isEvent function

Checkes whether the provided instance is an event (implements [`IEvent<TSubject, TEventArgs>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)).

```ts
function isEvent<TEvent extends IEvent<any, any> = IEvent<any, any>>(
  maybeEvent: any
): maybeEvent is TEvent
```

Source reference: [`src/events/isEvent.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/events/isEvent.ts#L9).

### Generic Parameters

* **TEvent** - The type of event to check, defaults to [`IEvent<TSubject, TEventArgs>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent).

  Type constraints: [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<[`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>.  
  Default value: [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<[`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>.

### Parameters

* **maybeEvent**: [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)  
The value to check if is an event.

### Returns: `maybeEvent` is _TEvent_

Returns ``true`` if the provided instance implements [`IEvent<TSubject, TEventArgs>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent); otherwise ``false``.