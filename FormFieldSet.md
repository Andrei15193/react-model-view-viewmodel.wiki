###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / FormFieldSet\<TFormFieldViewModel\> type

A set of form fields that can be used in generic parameter constraints.

```typescript
type FormFieldSet<TFormFieldViewModel extends IFormFieldViewModel<any>> = { readonly [key: string]: TFormFieldViewModel; }
```

### Template Parameters
* **TFormFieldViewModel**: the type of fileds the form contains.