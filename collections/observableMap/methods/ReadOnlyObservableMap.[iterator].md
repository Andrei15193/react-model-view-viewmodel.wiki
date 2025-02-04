###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / [iterator] method

Gets an iterator that provides each element in the map in an key-item tupple.

```ts
public [iterator](): IterableIterator<[TKey, TItem]>
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:47`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableMap/ReadOnlyObservableMap.ts#L47).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<\[_TKey_, _TItem_\]\>

An iterator going over key-item pairs for each element in the map.

### See also

* [Map.entries](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/entries)