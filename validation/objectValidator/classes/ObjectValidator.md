###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ObjectValidator\<TValidatable, TValidationError\> class

Represents a base implementation for an object validator.

Implements [IObjectValidator](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator)\<_TValidatable_, _TValidationError_\>.

```ts
class ObjectValidator<TValidatable extends IValidatable<TValidationError> | INotifyPropertiesChanged, TValidationError = string>
    implements IObjectValidator<TValidatable, TValidationError>
```

Source reference: [`src/validation/objectValidator/ObjectValidator.ts:26`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/ObjectValidator.ts#L26).

### Generic Parameters

* **TValidatable** - The instance type that is being validated.

  Type constraints: [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\> & [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.constructor)** - Initializes a new instance of the [`ObjectValidator<TValidatable, TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator) class.

### Properties

* `readonly` **[target](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.target)** - Gets the object that is being validated.
* `readonly` **[triggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.triggers)** - Gets the validation triggers that have been configured.
* `readonly` **[validators](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.validators)** - Gets the validators that have been configured.

### Methods

* **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.add)** - Configures the given validators and validates the target afterwards.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.reset)** - Resets the validator configuraiton, removes all triggers and validators and sets the error on the target to ``null``.
* **[validate](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator.validate)** - Validates the target using the currently configured validators. Validation does get triggered when the

### Inheritance Hierarchy

* **ObjectValidator\<TValidatable, TValidationError\>**