###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / keys method

Gets an iterator that provides each key in the map.

```ts
public keys(): IterableIterator<TKey, any, any>
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:66`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L66).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<_TKey_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over each key in the map.

### See also

* [Map.keys](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map/keys)