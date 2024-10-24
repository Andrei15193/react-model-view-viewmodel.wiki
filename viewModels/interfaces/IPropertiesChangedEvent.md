###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IPropertiesChangedEvent\<T\> interface

A specialized event for subscribing and unsubscribing from property changed events.

Extends [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_T_, [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) _T_)[]\>.

```ts
interface IPropertiesChangedEvent<T>
    extends IEvent<T, readonly (keyof T)[]>
```

Source reference: [`src/viewModels/IPropertiesChangedEvent.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/IPropertiesChangedEvent.ts#L8).

### Generic Parameters

* **T** - The type exposing a properties changed event.

### Methods

* **[subscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEvent.subscribe)** - Subscribes the given eventHandler to the event.
* **[unsubscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEvent.unsubscribe)** - Unsubscribes the given eventHandler to the event. The exact same object that was used to subscribe to the event must be passed as well.