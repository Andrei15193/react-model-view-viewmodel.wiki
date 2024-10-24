###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useObservableMap hook

Watches an observable map for changes. The map is the only hook dependency.

```ts
function useObservableMap<TObservableMap extends undefined | null | INotifyMapChanged<TKey, TItem>, TKey, TItem>(
  observableMap: TObservableMap
): TObservableMap
```

Source reference: [`src/hooks/UseObservableMap.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseObservableMap.ts#L12).

### Generic Parameters

* **TObservableMap** - The observable map type.

  Type constraints: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Parameters

* **observableMap**: _TObservableMap_  
The map to watch.

### Returns: _TObservableMap_

Returns the provided observable map.