###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form) / onSectionChanged method

Invoked when a section's properies change, this is a plugin method through which notification propagation can be made with ease.

```ts
protected onSectionChanged(
  section: Form<TValidationError>,
  changedProperties: readonly (keyof Form<TValidationError>)[]
): void
```

Source reference: [`src/forms/Form.ts:862`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/Form.ts#L862).

### Parameters

* **section**: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>)[]