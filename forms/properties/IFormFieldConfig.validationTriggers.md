###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IFormFieldConfig\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig) / validationTriggers property

Provides the validation triggers of the field, these can be later reconfigured.

Property type: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([WellKnownValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger) | [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)\>)[].

```ts
readonly validationTriggers?: readonly (WellKnownValidationTrigger | ValidationTrigger<unknown>)[]
```

Source reference: [`src/forms/FormField.ts:31`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormField.ts#L31).