###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / get method

This method overrides [ReadOnlyFormCollection.get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.get).

Gets the item at the provided index.

```ts
public get(
  index: number
): TForm
```

Source reference: [`src/forms/FormCollection.ts:83`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L83).

### Parameters

* **index**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from which to retrieve an item.

### Returns: _TForm_

The item at the provided index.

### See also

* [Array.at](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/at)