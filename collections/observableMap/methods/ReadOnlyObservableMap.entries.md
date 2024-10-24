###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / entries method

Gets an iterator that provides each element in the map in an key-item tupple.

```ts
public entries(): IterableIterator<[TKey, TItem], any, any>
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:56`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L56).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<\[_TKey_, _TItem_\], [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over key-item pairs for each element in the map.

### See also

* [Map.entries](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/entries)