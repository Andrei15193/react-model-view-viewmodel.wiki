###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / filter method

This method has multiple overloads.

----

Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing only the items the satisfy the given collection.

```ts
public filter<TContext>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => boolean,
  thisArg?: TContext
): TItem[]
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:378`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L378).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)  
The callback indicating which items to add in the result [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

* **thisArg**: _TContext_  
A value to use as context when evaluating items.

### Returns: _TItem_[]

A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items for which the provided ``predicate`` evaluated to ``true``.

### See also

* [Array.filter](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

----

Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing only the items the satisfy the given collection.

```ts
public filter<TResult, TContext>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => item is TResult,
  thisArg?: TContext
): TResult[]
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:388`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L388).

### Generic Parameters

* **TResult** - The type to convert each item to.

* **TContext** - The context type in which the callback is executed.

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => `item` is _TResult_  
The callback indicating which items to add in the result [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

* **thisArg**: _TContext_  
A value to use as context when evaluating items.

### Returns: _TResult_[]

A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items for which the provided ``predicate`` evaluated to ``true``.

### See also

* [Array.filter](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)