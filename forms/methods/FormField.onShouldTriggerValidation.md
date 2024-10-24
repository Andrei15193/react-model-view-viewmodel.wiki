###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField) / onShouldTriggerValidation method

Invoked when the current instance's properties change, this is a plugin method to help reduce
validations when changes do not have an effect on validation.

```ts
protected onShouldTriggerValidation(
  changedProperties: readonly (keyof FormField<TValue, TValidationError>)[]
): boolean
```

Source reference: [`src/forms/FormField.ts:218`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormField.ts#L218).

### Parameters

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<_TValue_, _TValidationError_\>)[]

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

### Remarks

By default, only changes to [`FormField.value`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField.value) triggers validation. Changes to any other properties,
such as [`FormField.error`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.error), [`FormField.isValid`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.isValid) and [`FormField.isInvalid`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.isInvalid) as well as any other
properties that get added to a field do not trigger validation.