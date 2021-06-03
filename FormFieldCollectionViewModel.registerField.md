###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) / registerField\<TValue\> method

Registers the provided [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) and returns it.

This is a protected method.

```typescript
protected registerField<TValue>(field: FormFieldViewModel<TValue>): FormFieldViewModel<TValue>
```

### Parameters
* **field**: [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel), the field to register.

### Returns: [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)
Returns the provided [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) that has been registered.