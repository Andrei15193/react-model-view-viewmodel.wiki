###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / every method

Checks whether all elements in the collection satisfy a given condition.

```ts
every<TContext>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => boolean,
  thisArg?: TContext
): boolean
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:241`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L241).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)  
The callback performing the check for each item.

* **thisArg**: _TContext_  
A value to use as context when checking items.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided ``predicate`` is ``true`` for all items; otherwise ``false``.

### See also

* [Array.every](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/every)