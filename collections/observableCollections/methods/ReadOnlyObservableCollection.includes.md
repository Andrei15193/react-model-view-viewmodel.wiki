###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / includes method

Checks whether the provided item is in the collection.

```ts
public includes(
  item: TItem,
  fromIndex?: number
): boolean
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:622`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L622).

### Parameters

* **item**: _TItem_  
The item to search for.

* **fromIndex**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from where to start the search.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided item is found in the collection; otherwise ``false``.

### See also

* [Array.includes](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)