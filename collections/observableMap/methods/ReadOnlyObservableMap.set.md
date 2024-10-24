###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / set method

Sets the provided ``item`` at the given ``key``. If there is an entry already exists with the given ``key``, then it is replaced.

```ts
protected set(
  key: TKey,
  item: TItem
): this
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:134`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L134).

### Parameters

* **key**: _TKey_  
The key to set the item at.

* **item**: _TItem_  
The item to add to the map.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

The observable map on which the operation is performed.

### See also

* [Map.set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/set)