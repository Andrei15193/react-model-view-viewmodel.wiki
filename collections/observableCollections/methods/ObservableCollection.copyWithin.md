###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) / copyWithin method

This method overrides [ReadOnlyObservableCollection.copyWithin](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.copyWithin).

Copies items inside the collection overwriting existing ones.

```ts
public copyWithin(
  target: number,
  start: number,
  end?: number
): this
```

Source reference: [`src/collections/observableCollections/ObservableCollection.ts:130`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ObservableCollection.ts#L130).

### Parameters

* **target**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index at which to start copying items, accepts both positive and negative values.

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from which to start copying items, accepts both positive and negative values.

* **end**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index until where to copy items, accepts both positive and negative values.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

### See also

* [Array.copyWithin](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)