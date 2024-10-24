###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / unshift method

This method overrides [ReadOnlyFormCollection.unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.unshift).

Inserts new elements at the start of the collection, and returns the new length of the collection.

```ts
public unshift(
  ...items: readonly TForm[]
): number
```

Source reference: [`src/forms/FormCollection.ts:64`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L64).

### Parameters

* **items** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) _TForm_[]  
Elements to insert at the start of the collection.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

The new length of the collection.

### See also

* [Array.unshift](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)