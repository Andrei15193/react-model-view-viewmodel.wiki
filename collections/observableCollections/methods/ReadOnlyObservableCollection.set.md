###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / set method

Sets the provided item at the provided index.

```ts
protected set(
  index: number,
  item: TItem
): number
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:860`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L860).

### Parameters

* **index**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index to which to set the item.

* **item**: _TItem_  
The item to set.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

The length of the collection.