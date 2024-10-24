###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator) / validate method

The method validating a given object.

```ts
validate(
  object: TValidatable
): undefined | null | TValidationError
```

Source reference: [`src/validation/IValidator.ts:27`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/IValidator.ts#L27).

### Parameters

* **object**: _TValidatable_  
The object to validate.

### Returns: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | _TValidationError_

Returns a validation error if there are any issues; otherwise ``null`` or ``undefined``.