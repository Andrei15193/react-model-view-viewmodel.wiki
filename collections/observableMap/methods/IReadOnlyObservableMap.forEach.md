###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap) / forEach method

Iterates over the entire map executing the ``callback`` for each pair.

```ts
forEach<TContext>(
  callback: (this: TContext, item: TItem, key: TKey, map: this) => void,
  thisArg?: TContext
): void
```

Source reference: [`src/collections/observableMap/IReadOnlyObservableMap.ts:67`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IReadOnlyObservableMap.ts#L67).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **callback**: (this:_TContext_, item:_TItem_, key:_TKey_, map:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void)  
The callback processing each item.

* **thisArg**: _TContext_  
A value to use as context when processing entries.

### See also

* [Map.forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/forEach)