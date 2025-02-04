###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / difference method

Generates a set that contains all items in the current one, but not in the provided collection.

```ts
public difference(
  other: Iterable<TItem> | ISetLike<TItem> | Set<TItem>
): Set<TItem>
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:158`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableSet/ReadOnlyObservableSet.ts#L158).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to exclude from the result.

### Returns: [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>

Returns a new set containing all items in the current one, but not in the provided collection.

### See also

* [Set.difference](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/difference)