###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / slice method

Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements starting at the provided ``start`` index up to, but not including, the provided ``end`` index.

```ts
public slice(
  start?: number,
  end?: number
): TItem[]
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:229`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L229).

### Parameters

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The inclusive index at which to start the sub-array, accepts both positive and negative values.

* **end**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The exclusive index at which the sub-array ends, accepts both positive and negative values.

### Returns: _TItem_[]

Returns a new array containing items from the provided ``start`` index up to the provided ``end`` index.

### See also

* [Array.slice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)