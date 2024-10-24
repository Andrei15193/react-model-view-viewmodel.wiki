###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IPropertiesChangedEventHandler\<T\> interface

A specialized interface for handling properties changed events.

Extends [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_T_, [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) _T_)[]\>.

```ts
interface IPropertiesChangedEventHandler<T>
    extends IEventHandler<T, readonly (keyof T)[]>
```

Source reference: [`src/viewModels/IPropertiesChangedEventHandler.ts:7`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/IPropertiesChangedEventHandler.ts#L7).

### Generic Parameters

* **T** - The type whose properties may change.

### Methods

* **[handle](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEventHandler.handle)** - The method that handles the event.