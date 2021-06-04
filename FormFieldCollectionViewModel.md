###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / FormFieldCollectionViewModel class

Represents a collection of fields. Typically, this is a enough to represent a form, however for a complex user form multiple such collections can be used as sections that make up the entire form.

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements  [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable).

This is an abstract class.

```typescript
abstract class FormFieldCollectionViewModel extends ViewModel implements IValidatable
```

### Properties
* **[fields](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.fields)**: a collection of registered fields.
* **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.isValid)**: a flag indicating whether the field is valid. Generally, when there is no associated error message and all registered fields are valid.
* **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.isInvalid)**: a flag indicating whether the field is invalid. Generally, when there is an associated error message or at least one registered field is invalid.
* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.error)**: an error message (or translation key) providing information as to why the field is invalid.

### Methods

* **[addField\<TValue\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.addField)**: registers a new [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) having the provided initial value and returns it.
* **[registerField\<TValue\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.registerField)**: registers the provided [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) and returns it.
* **[unregisterField\<TValue\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.unregisterField)**: unregisters the provided [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel).