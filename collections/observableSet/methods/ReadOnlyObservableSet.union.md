###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / union method

Generates a set that contains all items from both the current and the provided collection.

```ts
public union(
  other: Iterable<TItem, any, any> | ISetLike<TItem> | Set<TItem>
): Set<TItem>
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:189`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L189).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to check.

### Returns: [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>

Returns a new set containing all items from both the current and the provided collection.

### See also

* [Set.union](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/union)