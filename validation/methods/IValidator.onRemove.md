###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator) / onRemove method

Optional, a method that gets called when the validator is removed for an object.

```ts
onRemove(
  validatable: TValidatable
): void
```

Source reference: [`src/validation/IValidator.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/IValidator.ts#L20).

### Parameters

* **validatable**: _TValidatable_  
The object which will no longer be validated.