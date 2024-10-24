###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / map method

Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) constructed by mapping each item in the collection.

```ts
public map<TResult, TContext = void>(
  callback: (this: TContext, item: TItem, index: number, collection: this) => TResult,
  thisArg?: TContext
): TResult[]
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:356`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L356).

### Generic Parameters

* **TResult** - The type to map each item to.

* **TContext** - The context type in which the callback is executed.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Parameters

* **callback**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => _TResult_  
The callback mapping each item.

* **thisArg**: _TContext_  
A value to use as the callback context when mapping items.

### Returns: _TResult_[]

A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the mapped items.

### See also

* [Array.map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/map)