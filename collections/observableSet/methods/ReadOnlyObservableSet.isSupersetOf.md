###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / isSupersetOf method

Checks whether all items from the provided collection are contained by the current set.

```ts
public isSupersetOf(
  other: Iterable<TItem> | ISetLike<TItem> | Set<TItem>
): boolean
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:141`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableSet/ReadOnlyObservableSet.ts#L141).

### Parameters

* **other**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\> | [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\> | [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set)\<_TItem_\>  
The collection whose items to check.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if all items from the provided collection are found in the current set; otherwise ``false``.

### See also

* [Set.isSupersetOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/isSupersetOf)