###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form) / onFieldChanged method

Invoked when a field's properies change, this is a plugin method through which notification propagation can be made with ease.

```ts
protected onFieldChanged(
  field: FormField<unknown, TValidationError>,
  changedProperties: readonly (keyof FormField<unknown, TValidationError>)[]
): void
```

Source reference: [`src/forms/Form.ts:854`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/Form.ts#L854).

### Parameters

* **field**: [FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown), _TValidationError_\>

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown), _TValidationError_\>)[]