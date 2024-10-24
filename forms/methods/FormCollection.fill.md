###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / fill method

This method overrides [ReadOnlyFormCollection.fill](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.fill).

Fills the collection with the provided ``item``.

```ts
public fill(
  item: TForm,
  start?: number,
  end?: number
): this
```

Source reference: [`src/forms/FormCollection.ts:147`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L147).

### Parameters

* **item**: _TForm_  
The item to fill the collection with.

* **start**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from which to start filling the collection, accepts both positive and negative values.

* **end**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index until which to fill the collection, accepts both positive and negative values.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

The observable collection on which the operation is performed.

### See also

* [Array.fill](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)