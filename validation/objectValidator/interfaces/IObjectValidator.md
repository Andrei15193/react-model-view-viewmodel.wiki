###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObjectValidator\<TValidatable, TValidationError\> interface

Represents an object validator.

Extends [IReadOnlyObjectValidator](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator)\<_TValidatable_, _TValidationError_\>.

```ts
interface IObjectValidator<TValidatable extends IValidatable<TValidationError> | INotifyPropertiesChanged, TValidationError = string>
    extends IReadOnlyObjectValidator<TValidatable, TValidationError>
```

Source reference: [`src/validation/objectValidator/IObjectValidator.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/IObjectValidator.ts#L13).

### Generic Parameters

* **TValidatable** - The instance type that is being validated.

  Type constraints: [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\> & [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `readonly` **[triggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator.triggers)** - Gets the validation triggers that have been configured.
* `readonly` **[validators](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator.validators)** - Gets the validators that have been configured.
* `inherited` `readonly` **[target](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator.target)** - Gets the object that is being validated.

### Methods

* **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator.add)** - Configures the given validators and validates the target afterwards.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator.reset)** - Resets the validator configuraiton, removes all triggers and validators and sets the error on the target to ``null``.

### Implementations

* [ObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator)