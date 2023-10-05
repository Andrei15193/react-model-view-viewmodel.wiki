###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IFormFieldViewModelConfig\<TValue, TFormField\> class

Represents a base form field, in most scenarios this should be enough to cover all necessary form requirements.

```typescript
export interface IFormFieldViewModelConfig<TValue, TFormField extends IFormFieldViewModel<TValue> = FormFieldViewModel<TValue>> {
  readonly name: string;
  readonly initialValue: TValue;
  readonly validationConfig?: Omit<IValidationConfig<FormFieldViewModel<TValue>>, "target">;
  readonly validators?: readonly ValidatorCallback<FormFieldViewModel<TValue>>[];
}
```

### Template Parameters
* **TValue**: the type of values the field contains.
* **TFormField**: the type of field validators require. Must implement [IFormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel), defaults to [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel).

### Properties
* **name**: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String), required, the name of the field.
* **value**: _TValue_, optional, the value of the field, defaults to `initialValue`.
* **initialValue**: _TValue_, required, the initial value of the field.
* **validationConfig**: [Omit](https://www.typescriptlang.org/docs/handbook/utility-types.html#omittype-keys)\<[IValidationConfig](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig)\<[FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)\<_TValue_\>\>, `"target"`\>, optional, a validation config without the target as this is the field that is being initialized.
* **validators**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[ValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)\<[FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)\<_TValue_\>\>\> optional, a set of validators for the field.