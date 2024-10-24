###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useObservableCollection hook

Watches an observable collection for changes. The collection is the only hook dependency.

```ts
function useObservableCollection<TObservableCollection extends undefined | null | INotifyCollectionChanged<TItem> | INotifyCollectionReordered<TItem>, TItem>(
  observableCollection: TObservableCollection
): TObservableCollection
```

Source reference: [`src/hooks/UseObservableCollection.ts:11`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseObservableCollection.ts#L11).

### Generic Parameters

* **TObservableCollection** - The observable collection type.

  Type constraints: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\> | [INotifyCollectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered)\<_TItem_\>.

* **TItem** - The type of items the collection contains.

### Parameters

* **observableCollection**: _TObservableCollection_  
The collection to watch.

### Returns: _TObservableCollection_

Returns the provided observable collection.