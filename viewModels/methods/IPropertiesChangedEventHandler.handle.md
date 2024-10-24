###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IPropertiesChangedEventHandler\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEventHandler) / handle method

The method that handles the event.

```ts
handle(
  subject: T,
  changedProperties: readonly (keyof T)[]
): void
```

Source reference: [`src/viewModels/IPropertiesChangedEventHandler.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/IPropertiesChangedEventHandler.ts#L13).

### Parameters

* **subject**: _T_  
The object whose properties may have changed.

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) _T_)[]  
The properties that may have changed.