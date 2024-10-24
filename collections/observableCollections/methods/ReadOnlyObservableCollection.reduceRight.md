###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / reduceRight method

This method has multiple overloads.

----

Reduces the collection to a single item iterating the collection from end to start.

```ts
public reduceRight(
  callback: (previousItem: TItem, currentItem: TItem, currentIndex: number, collection: this) => TItem
): TItem
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:447`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L447).

### Parameters

* **callback**: (previousItem:_TItem_, currentItem:_TItem_, currentIndex:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => _TItem_  
The callback that aggregates two items at a time.

### Returns: _TItem_

Returns a single aggregated item.

### See also

* [Array.reduceRight](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight)

----

Reduces the collection to a single item iterating the collection from end to start.

```ts
public reduceRight<TResult>(
  callback: (result: TResult, item: TItem, index: number, collection: this) => TResult,
  initialValue: TResult
): TResult
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:456`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L456).

### Generic Parameters

* **TResult** - The result value type to which items are aggregated.

### Parameters

* **callback**: (result:_TResult_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => _TResult_  
The callback that aggregates one item and the previous value at a time.

* **initialValue**: _TResult_  
The initial value when aggregating the collection.

### Returns: _TResult_

Returns the value containing the aggregated collection.

### See also

* [Array.reduceRight](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight)