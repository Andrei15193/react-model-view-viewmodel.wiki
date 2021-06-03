###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) / addField\<TValue\> method

Registers a new [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) having the provided initial value and returns it.

This is a protected method.

```typescript
protected addField<TValue>(initialValue: TValue): FormFieldViewModel<TValue>
```

### Parameters
* **initialValue**: _TValue_, the initial value of the field.

### Returns: [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)
Returns the registered [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel).