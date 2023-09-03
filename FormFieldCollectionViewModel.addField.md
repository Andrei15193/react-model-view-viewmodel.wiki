###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) / addField\<TValue\> method

----

### DEPRECATED!

In future versions this method will be removed. It was introduced mostly for utility purposes, however there are beter ways of adding fields, see [create](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel.create).

----

Registers a new [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) having the provided initial value and returns it.

This is a [protected](https://www.typescriptlang.org/docs/handbook/2/classes.html#protected) method.

```typescript
protected addField<TValue>(name: string, initialValue: TValue): FormFieldViewModel<TValue>
```

### Parameters
* **name**: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String), the name of the field.
* **initialValue**: _TValue_, the initial value of the field.

### Returns: [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)
Returns the registered [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel).