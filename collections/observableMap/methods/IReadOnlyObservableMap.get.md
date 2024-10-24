###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap) / get method

Looks up provided key and returns the associated item if one exists; otherwise ``undefined``.

```ts
get(
  key: TKey
): undefined | TItem
```

Source reference: [`src/collections/observableMap/IReadOnlyObservableMap.ts:58`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IReadOnlyObservableMap.ts#L58).

### Parameters

* **key**: _TKey_  
The key to check.

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TItem_

Returns the associated value if one can be found; otherwise ``undefined``.

### See also

* [Map.get](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/get)