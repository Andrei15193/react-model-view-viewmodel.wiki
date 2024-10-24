###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) / splice method

This method overrides [ReadOnlyObservableCollection.splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.splice).

Removes and/or adds elements to the collection and returns the deleted elements.

```ts
public splice(
  start: number,
  deleteCount?: number,
  ...items: readonly TItem[]
): TItem[]
```

Source reference: [`src/collections/observableCollections/ObservableCollection.ts:100`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ObservableCollection.ts#L100).

### Parameters

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The zero-based location in the collection from which to start removing elements.

* **deleteCount**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The number of elements to remove.

* **items** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) _TItem_[]  
The items to insert at the given start location.

### Returns: _TItem_[]

An array containing the elements that were deleted.

### See also

* [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)