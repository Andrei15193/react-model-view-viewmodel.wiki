###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / Input\<TValue\> component

----

### DEPRECATED!

In future versions this component will be removed. This was only added to handle the [IFormFieldViewModel.isFocused](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel.isFocused), however this is not something view models should handle.

----

A helper component for binding the focus events to the field.

```xml
<Input field={...} ... />
```

### Template Parameters
* **TValue**: the type of values the field contains.

### Component Props
```typescript
interface IInputProps<TValue> extends DetailedHTMLProps<InputHTMLAttributes<HTMLInputElement>, HTMLInputElement> {
    readonly field: IFormFieldViewModel<TValue>;
}
```

Extends standard HTML input props
* **field**: [IFormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel), the field to bind the focus events to.