###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyValidatable\<TValidationError\> interface

Represents a read-only validatable object.

```ts
interface IReadOnlyValidatable<TValidationError = string>
```

Source reference: [`src/validation/IReadOnlyValidatable.ts:5`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0/src/validation/IReadOnlyValidatable.ts#L5).

### Generic Parameters

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `readonly` **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.error)** - Gets the error message when the object is invalid.
* `readonly` **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)** - A flag indicating whether the object is invalid.
* `readonly` **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid)** - A flag indicating whether the object is valid.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)