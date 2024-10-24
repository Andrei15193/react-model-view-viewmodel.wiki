###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / every method

Checks whether all elements in the collection satisfy a given condition.

```ts
public every<TContext = void>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => boolean,
  thisArg?: TContext
): boolean
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:289`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L289).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)  
The callback performing the check for each item.

* **thisArg**: _TContext_  
A value to use as context when checking items.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided ``predicate`` is ``true`` for all items; otherwise ``false``.

### See also

* [Array.every](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/every)