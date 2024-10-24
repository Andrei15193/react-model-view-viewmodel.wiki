###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObjectValidatorConfig\<TValidatable, TValidationError\> interface

Represents the object validator configuration.

```ts
interface IObjectValidatorConfig<TValidatable extends IValidatable<TValidationError> | INotifyPropertiesChanged, TValidationError = string>
```

Source reference: [`src/validation/objectValidator/ObjectValidator.ts:15`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/ObjectValidator.ts#L15).

### Generic Parameters

* **TValidatable** - The instance type that is being validated.

  Type constraints: [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\> & [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `readonly` **[target](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidatorConfig.target)**

### Methods

* `optional` **[shouldTargetTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidatorConfig.shouldTargetTriggerValidation)**