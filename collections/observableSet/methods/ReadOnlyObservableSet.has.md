###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / has method

Checks whether the provided item is in the collection.

```ts
public has(
  item: TItem
): boolean
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:87`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L87).

### Parameters

* **item**: _TItem_  
The item to search for.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided item is found in the collection; otherwise ``false``.

### See also

* [Set.has](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/has)