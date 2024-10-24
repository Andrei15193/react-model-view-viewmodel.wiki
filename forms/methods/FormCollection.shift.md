###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / shift method

This method overrides [ReadOnlyFormCollection.shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.shift).

Removes the first element from the collection and returns it. If the collection is empty, ``undefined`` is returned.

```ts
public shift(): undefined | TForm
```

Source reference: [`src/forms/FormCollection.ts:73`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L73).

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TForm_

The first element in the collection that was removed.

### See also

* [Array.shift](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)