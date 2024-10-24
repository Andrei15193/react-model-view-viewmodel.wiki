###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator) / add method

Configures the given validators and validates the target afterwards.

```ts
public add(
  ...validators: readonly (IValidator<TValidatable, TValidationError> | ValidatorCallback<TValidatable, TValidationError>)[]
): this
```

Source reference: [`src/validation/objectValidator/ObjectValidator.ts:113`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/ObjectValidator.ts#L113).

### Parameters

* **validators** ([rest](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Functions/rest_parameters)): [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([IValidator](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator)\<_TValidatable_, _TValidationError_\> | [ValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)\<_TValidatable_, _TValidationError_\>)[]  
The validators to add.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

Returns the current object validator.