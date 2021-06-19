###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IFormFieldViewModel\<TValue\> interface

Represents a form field interface exposing mixture of read-only and read-write properties in order to provide the minimum required set of properties that must be read-write while all other properties can only be read.

Extends [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged) and [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable).

```typescript
interface IFormFieldViewModel<TValue> extends INotifyPropertiesChanged, IReadOnlyValidatable
```

### Template Parameters
* **TValue**: the type of values the field contains.

### Properties
* **[name](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.name)**: the name of the field.
* **[initialValue](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.initialValue)**: the initial value of the field. Useful in scenarios where the input should be highlighted if the field has changed.
* **[value](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.value)**: the current value of the field.
* **[isTouched](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.isTouched)**: a flag indicating whether the field has been touched. Useful for cases when the error message should be displayed only if the field has been touched.
* **[isFocused](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.isFocused)**: a flag indicating whether the field is focused.