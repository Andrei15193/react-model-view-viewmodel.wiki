###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IValidator\<TValidatable, TValidationError\> interface

Represents a validator, generally a callback performing the validation is enough, however there are cases when
additional actions need to be performed, such as flags, when a validator is added.

```ts
interface IValidator<TValidatable extends IReadOnlyValidatable<TValidationError>, TValidationError = string>
```

Source reference: [`src/validation/IValidator.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/IValidator.ts#L10).

### Generic Parameters

* **TValidatable** - The instance type that is being validated.

  Type constraints: [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Methods

* `optional` **[onAdd](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator.onAdd)** - Optional, a method that gets called when the validator is configured for an object.
* `optional` **[onRemove](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator.onRemove)** - Optional, a method that gets called when the validator is removed for an object.
* **[validate](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator.validate)** - The method validating a given object.