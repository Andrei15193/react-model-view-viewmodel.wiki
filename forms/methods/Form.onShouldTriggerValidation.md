###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form) / onShouldTriggerValidation method

Invoked when the current instance's properties change, this is a plugin method to help reduce validations when changes do not
have an effect on validation.

```ts
protected onShouldTriggerValidation(
  changedProperties: readonly (keyof Form<TValidationError>)[]
): boolean
```

Source reference: [`src/forms/Form.ts:879`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.1/src/forms/Form.ts#L879).

### Parameters

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>)[]

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if a validation should be triggered for the given changed properties; otherwise ``false``.