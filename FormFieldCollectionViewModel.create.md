###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) / create method

Initializes a new form with the given fields.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) static method.

```typescript
public static create<TFormFieldViewModel extends IFormFieldViewModel<any>, TFormFields extends FormFieldSet<TFormFieldViewModel>>(fields: TFormFields): FormFieldCollectionViewModel<TFormFieldViewModel> & TFormFields
```

### Template Parameters
* **TFormFieldViewModel**: the type of fields the form contains.
* **TFormFields**: the set of fields present on the form.

### Parameters
* **fields**: _TFormFields_, the form fields.

### Returns: _TFormFieldViewModel_
Returns a new instance of the [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) class having the provided fields.