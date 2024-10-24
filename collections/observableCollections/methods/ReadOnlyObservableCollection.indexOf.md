###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / indexOf method

Returns the first index of an item, or ``-1`` if none can be found.

```ts
public indexOf(
  searchElement: TItem,
  fromIndex?: number
): number
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:250`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L250).

### Parameters

* **searchElement**: _TItem_  
The item to search for.

* **fromIndex**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from where to start the search, accepts both positive and negative values.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

Returns the index where the provided ``searchElement`` was first found; otherwise ``-1``.

### See also

* [Array.indexOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)