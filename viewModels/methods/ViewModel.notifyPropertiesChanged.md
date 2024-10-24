###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel) / notifyPropertiesChanged method

Notifies all observers that the provided properties may have changed.

```ts
protected notifyPropertiesChanged(
  changedProperty: keyof this,
  ...otherChangedProperties: readonly (keyof this)[]
): void
```

Source reference: [`src/viewModels/ViewModel.ts:29`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/ViewModel.ts#L29).

### Parameters

* **changedProperty**: [`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)  
The name of the property that may have changed.

* **otherChangedProperties** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this))[]  
The name of other properties that may have changed.