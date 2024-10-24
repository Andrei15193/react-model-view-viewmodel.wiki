###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) / pop method

This method overrides [ReadOnlyObservableCollection.pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.pop).

Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.

```ts
public pop(): undefined | TItem
```

Source reference: [`src/collections/observableCollections/ObservableCollection.ts:49`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ObservableCollection.ts#L49).

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TItem_

The last element in the collection that was removed.

### See also

* [Array.pop](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)