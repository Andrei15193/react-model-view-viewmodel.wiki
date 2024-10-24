###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) / sort method

This method overrides [ReadOnlyFormCollection.sort](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.sort).

Reverses the items in the collections and returns the observable collection.

```ts
public sort(
  compareCallback?: (left: Exclude<TForm, undefined>, right: Exclude<TForm, undefined>) => number
): this
```

Source reference: [`src/forms/FormCollection.ts:115`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L115).

### Parameters

* **compareCallback**: (left:[Exclude](https://www.typescriptlang.org/docs/handbook/utility-types.html#excludeuniontype-excludedmembers)\<_TForm_, [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)\>, right:[Exclude](https://www.typescriptlang.org/docs/handbook/utility-types.html#excludeuniontype-excludedmembers)\<_TForm_, [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)\>) => [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
Optional, a callback used to determine the sort order between two items.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

The observable collection on which the operation is performed.

### See also

* [Array.sort](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)