###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / forEach method

Iterates over the entire collections executing the ``callback`` for each.

```ts
forEach<TContext>(
  callback: (this: TContext, item: TItem, index: number, collection: this) => void,
  thisArg?: TContext
): void
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:78`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L78).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **callback**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void)  
The callback processing each item.

* **thisArg**: _TContext_  
A value to use as context when processing items.

### See also

* [Array.forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)