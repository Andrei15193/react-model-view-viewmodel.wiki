###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap) / constructor

Initializes a new instance of the [`ObservableMap<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap) class.

```ts
public constructor(
  entries?: Iterable<readonly [TKey, TItem], any, any>
)
```

Source reference: [`src/collections/observableMap/ObservableMap.ts:14`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ObservableMap.ts#L14).

### Parameters

* **entries**: [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<[`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) \[_TKey_, _TItem_\], [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>  
The key-value pairs to initialize the map with.