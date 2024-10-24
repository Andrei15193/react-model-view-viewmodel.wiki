###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / isSubsetOf method

Checks whether all items from the current set are contained by the provided collection.

```ts
public isSubsetOf(
  other: Iterable<TItem, any, any> | ISetLike<TItem> | Set<TItem>
): boolean
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:115`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L115).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to check.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if all items in the current set are found in the provided collection; otherwise ``false``.

### See also

* [Set.isSubsetOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/isSubsetOf)