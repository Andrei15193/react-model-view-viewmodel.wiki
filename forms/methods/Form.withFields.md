###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form) / withFields method

Adds the provided fields to the form, returns an observable collection containing them.

Any changes made to the returned collection is reflected in the form as well, added fields are
added, removed fields are removed, sorting or moving fields around are moved in the form as well.

```ts
protected withFields(
  ...fields: readonly FormField<any, TValidationError>[]
): IObservableCollection<FormField<any, TValidationError>>
```

Source reference: [`src/forms/Form.ts:704`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/Form.ts#L704).

### Parameters

* **fields** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<[`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), _TValidationError_\>[]  
The fields to add to the form.

### Returns: [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection)\<[FormField](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)\<[`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), _TValidationError_\>\>

Returns a collection containing the provided fields. The form reacts to changes made in
the returned collection always keeping in sync.

### Guidance: Defining a Form

This method adds the provided fields to the form, a necessary step to watch the form fields for
changes as well as their validity. The [`Form.isValid`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.isValid) and [`Form.isInvalid`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.isInvalid) properties
are dependent on the fields.

````ts
class MyForm extends Form {
  public constructor() {
    super();

    this.withFields(
      this.name = new FormField({
        name: 'name',
        initialValue: ''
      })
    );
  }

  public readonly name: FormField<string>;
}
````

### See also

* [`Form.withSections`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.withSections)
* [`Form.withSectionsCollection`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.withSectionsCollection)