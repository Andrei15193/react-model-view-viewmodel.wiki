###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator) / validate method

Validates the target using the currently configured validators. Validation does get triggered when the
target changes or when a trigger notifies that a validation should occur.

Only use this method for specific cases where a validation need to be manually triggered, usually this
should not be the case.

```ts
public validate(): null | TValidationError
```

Source reference: [`src/validation/objectValidator/ObjectValidator.ts:134`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/ObjectValidator.ts#L134).

### Returns: [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | _TValidationError_