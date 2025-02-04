###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / symmetricDifference method

Generates a set that contains all items from both the current and provided collection, but are not contained by both.

```ts
public symmetricDifference(
  other: Iterable<TItem> | ISetLike<TItem> | Set<TItem>
): Set<TItem>
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:207`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableSet/ReadOnlyObservableSet.ts#L207).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to check.

### Returns: [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>

Returns a new set containing all items from both the current and provided collection, but not contained by both.

### See also

* [Set.symmetricDifference](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/symmetricDifference)