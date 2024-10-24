###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) / constructor

Initializes a new instance of the [`ReadOnlyObservableMap<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) class.

```ts
public constructor(
  entries?: Iterable<readonly [TKey, TItem], any, any>
)
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:21`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L21).

### Parameters

* **entries**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<[`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) \[_TKey_, _TItem_\], [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>  
The key-value pairs to initialize the map with.