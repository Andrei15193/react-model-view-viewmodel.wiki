###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / isDisjointFrom method

Checks whether there are no items common in both the current set and the provided collection.

```ts
public isDisjointFrom(
  other: Iterable<TItem, any, any> | ISetLike<TItem> | Set<TItem>
): boolean
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:97`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L97).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to check.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if there are no items common in both the current set and the provided collection; otherwise ``false``.

### See also

* [Set.isDisjointFrom](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/isDisjointFrom)