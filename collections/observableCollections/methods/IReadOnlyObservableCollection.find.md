###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / find method

This method has multiple overloads.

----

Returns the first item that satisfies the given condition.

```ts
find<TContext>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => boolean,
  thisArg?: TContext
): undefined | TItem
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:135`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L135).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)  
The callback performing the check.

* **thisArg**: _TContext_  
A value to use as context when evaluating items.

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TItem_

Returns the first item for which the provided ``predicate`` evaluates to ``true``; otherwise ``undefined``.

### See also

* [Array.find](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/find)

----

Returns the first item that satisfies the given condition.

```ts
find<TResult, TContext>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => item is TResult,
  thisArg?: TContext
): undefined | TResult
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:145`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L145).

### Generic Parameters

* **TResult** - The type of item to return.

* **TContext** - The context type in which the callback is executed.

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => `item` is _TResult_  
The callback performing the check.

* **thisArg**: _TContext_  
A value to use as context when evaluating items.

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TResult_

Returns the first item for which the provided ``predicate`` evaluates to ``true``; otherwise ``undefined``.

### See also

* [Array.find](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/find)