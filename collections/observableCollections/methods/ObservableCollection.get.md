###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) / get method

This method overrides [ReadOnlyObservableCollection.get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.get).

Gets the item at the provided index.

```ts
public get(
  index: number
): TItem
```

Source reference: [`src/collections/observableCollections/ObservableCollection.ts:78`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ObservableCollection.ts#L78).

### Parameters

* **index**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from which to retrieve an item.

### Returns: _TItem_

The item at the provided index.

### See also

* [Array.at](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/at)