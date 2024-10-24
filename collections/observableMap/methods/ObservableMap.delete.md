###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap) / delete method

This method overrides [ReadOnlyObservableMap.delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.delete).

Removes the entry having the given given ``key`` from the map.

```ts
public delete(
  key: TKey
): boolean
```

Source reference: [`src/collections/observableMap/ObservableMap.ts:35`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ObservableMap.ts#L35).

### Parameters

* **key**: _TKey_  
The key identifying the entry to remove.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if an entry was found and removed from the map; otherwise ``false``.

### See also

* [Map.delete](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/delete)