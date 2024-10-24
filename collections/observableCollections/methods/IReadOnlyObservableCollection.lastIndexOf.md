###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / lastIndexOf method

Returns the last index of an item, or ``-1`` if none can be found.

```ts
lastIndexOf(
  searchElement: TItem,
  fromIndex?: number
): number
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:105`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L105).

### Parameters

* **searchElement**: _TItem_  
The item to search for.

* **fromIndex**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from where to start searching backwards.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

Returns the index where the provided ``searchElement`` was last found; otherwise ``-1``.

### See also

* [Array.lastIndexOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/lastIndexOf)