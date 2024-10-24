###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection) / onShouldTriggerValidation method

Invoked when the current instance's properties change, this is a plugin method to help reduce validations when changes do not
have an effect on validation.

```ts
protected onShouldTriggerValidation(
  changedProperties: readonly (keyof ReadOnlyFormCollection<TForm, TValidationError>)[]
): boolean
```

Source reference: [`src/forms/ReadOnlyFormCollection.ts:170`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/ReadOnlyFormCollection.ts#L170).

### Parameters

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [ReadOnlyFormCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)\<_TForm_, _TValidationError_\>)[]

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)