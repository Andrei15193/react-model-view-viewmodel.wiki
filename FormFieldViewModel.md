###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / FormFieldViewModel\<TValue\> class

Represents a base form field, in most scenarios this should be enough to cover all necessary form requirements.

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements [IFormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel) and [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable).

```typescript
class FormFieldViewModel<TValue> extends ViewModel implements IFormFieldViewModel<TValue>, IValidatable
```

### Template Parameters
* **TValue**: the type of values the field contains.

### Constructors
* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.constructor)**: initializes a new instance of the [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) class.

### Properties
* **[name](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.name)**: the name of the field.
* **[initialValue](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.initialValue)**: the initial value of the field. Useful in scenarios where the input should be highlighted if the field has changed.
* **[value](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.value)**: the current value of the field.
* **[isTouched](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.isTouched)**: a flag indicating whether the field has been touched. Useful for cases when the error message should be displayed only if the field has been touched.
* **[isFocused](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.isFocused)**: a flag indicating whether the field is focused.
* **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.isValid)**: a flag indicating whether the field is valid. Generally, when there is no associated error message.
* **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.isInvalid)**: a flag indicating whether the field is invalid. Generally, when there is an associated error message.
* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.error)**: an error message (or translation key) providing information as to why the field is invalid.