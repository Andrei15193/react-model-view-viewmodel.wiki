###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IFormFieldConfig\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig) / validators property

Provides the validators of the field, these can be later reconfigured.

Property type: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([IValidator](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator)\<[FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<_TValue_, _TValidationError_\>, _TValidationError_\> | [ValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)\<[FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<_TValue_, _TValidationError_\>, _TValidationError_\>)[].

```ts
readonly validators?: readonly (IValidator<FormField<TValue, TValidationError>, TValidationError> | ValidatorCallback<FormField<TValue, TValidationError>, TValidationError>)[]
```

Source reference: [`src/forms/FormField.ts:27`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormField.ts#L27).