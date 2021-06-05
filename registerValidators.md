###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / registerValidators\<TValidatableViewModel\> function

Registers and applies the provided validators returning a clean-up callback.

The validators are applied one after the other until the first one returns an error message (a value different from [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)).

Whenever a property has changed (except for [error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error), [isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid) and [isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)) on the validatable, a new validation is performed.

```typescript
function registerValidators<TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(validatable: TValidatableViewModel, validators: readonly ValidatorCallback<TValidatableViewModel>[]): UnsubscribeCallback
function registerValidators<TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(validatableConfig: IValidationConfig<TValidatableViewModel>, validators: readonly ValidatorCallback<TValidatableViewModel>[]): UnsubscribeCallback
```

### Template Parameters
* **TValidatableViewModel**: the type of validatable objects that are registered for validation. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
*
  * **validatable**: _TValidatableViewModel_, the type of validatable objects that are registered for validation.
  * **validationConfig**: [IValidationConfig](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig)\<_TValidatableViewModel_\>, the config for setting up validation.
* **validators**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[ValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)\<_TValidatableViewModel_\>\>, the callback validators that handle validation.

### Returns: [UnsubscribeCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/UnsubscribeCallback)
Returns a clean-up callback that unsubscribes all event registrations.