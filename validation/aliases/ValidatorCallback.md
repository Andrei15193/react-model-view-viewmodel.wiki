###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidatorCallback\<TValidatable, TValidationError\> alias

Represents a callback which validates a given object.

```ts
type ValidatorCallback<TValidatable extends IReadOnlyValidatable<TValidationError>, TValidationError = string>
  = IValidator<TValidatable, TValidationError>["validate"];
```

Source reference: [`src/validation/IValidator.ts:35`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/IValidator.ts#L35).

### Generic Parameters

* **TValidatable**

  Type constraints: [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable)\<_TValidationError_\>.

* **TValidationError**

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).