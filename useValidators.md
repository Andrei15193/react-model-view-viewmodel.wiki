###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useValidators\<TValidatableViewModel\> hook

Registers and applies the provided validators. The validatable and validators are part of the dependencies.

The validators are applied one after the other until the first one returns an error message (a value different from [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)).

Whenever a property has changed (except for [error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error), [isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid) and [isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)) on the validatable, a new validation is performed.

```typescript
function useValidators<TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(validatable: TValidatableViewModel, validators: readonly ValidatorCallback<TValidatableViewModel>[]): void
function useValidators<TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(validationConfig: IValidationConfig<TValidatableViewModel>, validators: readonly ValidatorCallback<TValidatableViewModel>[]): void
```

### Template Parameters
* **TValidatableViewModel**: the type of validatable objects that are registered for validation. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
*
  * **validatable**: _TValidatableViewModel_, the object that will be validated by the provided validators.
  * **validationConfig**: [IValidationConfig](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig)\<_TValidatableViewModel_\>, the config for setting up validation.
* **validators**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[ValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)\<_TValidatableViewModel_\>\>, the callback validators that handle validation.