###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IFormFieldConfig\<TValue, TValidationError\> interface

Represents the configuration of a field, this can be extended for custom fields to easily add more features.

```ts
interface IFormFieldConfig<TValue, TValidationError = string>
```

Source reference: [`src/forms/FormField.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormField.ts#L9).

### Generic Parameters

* **TValue** - The value of the field.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `readonly` **[initialValue](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig.initialValue)** - Provides the initial value of the field.
* `readonly` **[name](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig.name)** - Provides the name of the field.
* `readonly` `optional` **[validationTriggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig.validationTriggers)** - Provides the validation triggers of the field, these can be later reconfigured.
* `readonly` `optional` **[validators](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig.validators)** - Provides the validators of the field, these can be later reconfigured.
* `readonly` `optional` **[value](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig.value)** - Provides the value of the field.