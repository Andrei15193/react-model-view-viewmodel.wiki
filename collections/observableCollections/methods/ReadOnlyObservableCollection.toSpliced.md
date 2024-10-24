###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / toSpliced method

Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the spliced items of the collection.

```ts
public toSpliced(
  start: number,
  deleteCount?: number,
  ...items: readonly TItem[]
): TItem[]
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:678`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L678).

### Parameters

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from which to start removing items, accepts both positive and negative values.

* **deleteCount**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The number of elements to remove.

* **items** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) _TItem_[]  
The items to insert at the given start location.

### Returns: _TItem_[]

A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) without the removed items and containing the replacements.

### See also

* [`ObservableCollection.splice`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.splice)
* [Array.toSpliced](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/toSpliced)