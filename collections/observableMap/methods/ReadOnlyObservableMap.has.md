###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / has method

Checks whether there is a value associated with the provided key.

```ts
public has(
  key: TKey
): boolean
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:87`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L87).

### Parameters

* **key**: _TKey_  
The key to check.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided key is found in the map; otherwise ``false``.

### See also

* [Map.has](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/has)