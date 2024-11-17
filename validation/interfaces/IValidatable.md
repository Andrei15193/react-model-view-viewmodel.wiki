###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IValidatable\<TValidationError\> interface

Represents a validatable object.

Extends [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable)\<_TValidationError_\>.

```ts
interface IValidatable<TValidationError = string>
    extends IReadOnlyValidatable<TValidationError>
```

Source reference: [`src/validation/IValidatable.ts:7`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0/src/validation/IValidatable.ts#L7).

### Generic Parameters

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error)** - Gets or sets the error message when the object is invalid.
* `inherited` `readonly` **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)** - A flag indicating whether the object is invalid.
* `inherited` `readonly` **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid)** - A flag indicating whether the object is valid.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)