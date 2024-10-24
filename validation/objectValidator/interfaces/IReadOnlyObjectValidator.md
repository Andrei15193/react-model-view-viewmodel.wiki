###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyObjectValidator\<TValidatable, TValidationError\> interface

Represents a read-only object validator.

```ts
interface IReadOnlyObjectValidator<TValidatable extends IReadOnlyValidatable<TValidationError> | INotifyPropertiesChanged, TValidationError = string>
```

Source reference: [`src/validation/objectValidator/IReadOnlyObjectValidator.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/IReadOnlyObjectValidator.ts#L12).

### Generic Parameters

* **TValidatable** - The instance type that is being validated.

  Type constraints: [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable)\<_TValidationError_\> & [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `readonly` **[target](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator.target)** - Gets the object that is being validated.
* `readonly` **[triggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator.triggers)** - Gets the validation triggers that have been configured.
* `readonly` **[validators](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator.validators)** - Gets the validators that have been configured.

### Methods

* **[validate](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator.validate)** - Validates the target using the currently configured validators. Validation does get triggered when the

### Implementations

* [ObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator)