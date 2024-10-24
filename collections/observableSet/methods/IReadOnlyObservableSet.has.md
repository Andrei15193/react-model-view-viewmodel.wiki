###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet) / has method

Checks whether the provided item is in the set.

```ts
has(
  item: TItem
): boolean
```

Source reference: [`src/collections/observableSet/IReadOnlyObservableSet.ts:50`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IReadOnlyObservableSet.ts#L50).

### Parameters

* **item**: _TItem_  
The item to search for.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided item is found in the set; otherwise ``false``.

### See also

* [Set.has](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/has)