###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / reduceRight method

Aggregates the collection to a single item by iterating the collection from end to start.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public reduceRight(callbackfn: (previousValue: TItem, currentItem: TItem, currentIndex: number, array: readonly TItem[]) => TItem): TItem
```

### Parameters
* **callbackfn**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback that aggregates two items at a time.
  #### Parameters:
  * **previousValue**: _TItem_, the current result value, returned from a previous invocation of the callback.
  * **currentItem**: _TItem_, the item being processed.
  * **currentIndex**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being processed.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: _TItem_
  Returns the result of the aggregation between the ``previousValue`` and ``currentItem``.

### Returns: _TItem_
Returns a single aggregated item.

### See
* [Array.reduceRight](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight)

----

Aggregates the collection to a single value by iterating the collection from end to start.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public reduce<TResult>(callbackfn: (previousValue: TResult, currentItem: TItem, currentIndex: number, array: readonly TItem[]) => TResult, initialValue: TResult): TResult
```

### Template Parameters
* **TResult**: the type of value to aggregate the collection to.

### Parameters
* **callbackfn**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback that aggregates one item and the previous value at a time.
  #### Parameters:
  * **previousValue**: _TResult_, the current result value, returned from a previous invocation of the callback.
  * **currentItem**: _TItem_, the item being processed.
  * **currentIndex**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being processed.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: _TResult_
  Returns the result of the aggregation between the ``previousValue`` and ``currentItem``.
* **initialValue**: ``TResult``, the initial value when aggregating the collection.

### Returns: _TResult_
Returns the value containing the aggregated collection.

### See
* [Array.reduceRight](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight)
