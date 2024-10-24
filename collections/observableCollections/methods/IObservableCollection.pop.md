###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / pop method

Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.

```ts
pop(): undefined | TItem
```

Source reference: [`src/collections/observableCollections/IObservableCollection.ts:28`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IObservableCollection.ts#L28).

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TItem_

The last element in the collection that was removed.

### See also

* [Array.pop](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)