###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / splice method

This method overrides [ReadOnlyFormCollection.splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.splice).

Removes and/or adds elements to the collection and returns the deleted elements.

```ts
public splice(
  start: number,
  deleteCount?: number,
  ...items: readonly TForm[]
): TForm[]
```

Source reference: [`src/forms/FormCollection.ts:105`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L105).

### Parameters

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The zero-based location in the collection from which to start removing elements.

* **deleteCount**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The number of elements to remove.

* **items** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) _TForm_[]  
The items to insert at the given start location.

### Returns: _TForm_[]

An array containing the elements that were deleted.

### See also

* [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)