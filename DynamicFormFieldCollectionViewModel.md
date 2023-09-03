###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DynamicFormFieldCollectionViewModel\<TFormFieldViewModel, TFormFields\> class

A helper class for creating forms, can be extended or reused to implement a similar feature to [FormFieldCollectionViewModel.create](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel.create).

[FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel)

```typescript
class DynamicFormFieldCollectionViewModel<TFormFieldViewModel extends IFormFieldViewModel<any>, TFormFields extends FormFieldSet<TFormFieldViewModel>> extends FormFieldCollectionViewModel<TFormFieldViewModel>
```

### Template Parameters
* **TFormFieldViewModel**: the type of fields the form contains. Defaults to [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel).
* **TFormFields**: the set of fields to register on the form.

### Constructors
* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DynamicFormFieldCollectionViewModel.constructor)**: initializes a new instance of the [DynamicFormFieldCollectionViewModel\<_TFormFieldViewModel_, _TFormFields_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DynamicFormFieldCollectionViewModel) class.