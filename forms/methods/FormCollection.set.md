###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / set method

This method overrides [ReadOnlyFormCollection.set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.set).

Sets the provided item at the provided index.

```ts
public set(
  index: number,
  item: TForm
): number
```

Source reference: [`src/forms/FormCollection.ts:93`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L93).

### Parameters

* **index**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index to which to set the item.

* **item**: _TForm_  
The item to set.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

The length of the collection.