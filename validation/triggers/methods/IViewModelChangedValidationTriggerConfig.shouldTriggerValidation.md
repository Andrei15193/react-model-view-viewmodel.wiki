###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IViewModelChangedValidationTriggerConfig\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IViewModelChangedValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  viewModel: TViewModel,
  changedProperties: readonly (keyof TViewModel)[]
): boolean
```

Source reference: [`src/validation/triggers/ViewModelChangedValidationTrigger.ts:19`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ViewModelChangedValidationTrigger.ts#L19).

### Parameters

* **viewModel**: _TViewModel_  
The view model that has changed.

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) _TViewModel_)[]  
The properties that have changed on the view model.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)