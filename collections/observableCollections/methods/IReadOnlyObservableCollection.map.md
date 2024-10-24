###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / map method

Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) constructed by mapping each item in the collection.

```ts
map<TResult, TContext>(
  callback: (this: TContext, item: TItem, index: number, collection: this) => TResult,
  thisArg?: TContext
): TResult[]
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:184`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L184).

### Generic Parameters

* **TResult** - The type to map each item to.

* **TContext** - The context type in which the callback is executed.

### Parameters

* **callback**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => _TResult_  
The callback mapping each item.

* **thisArg**: _TContext_  
A value to use as the callback context when mapping items.

### Returns: _TResult_[]

A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the mapped items.

### See also

* [Array.map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/map)