###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / pop method

This method overrides [ReadOnlyFormCollection.pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.pop).

Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.

```ts
public pop(): undefined | TForm
```

Source reference: [`src/forms/FormCollection.ts:54`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L54).

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | _TForm_

The last element in the collection that was removed.

### See also

* [Array.pop](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)