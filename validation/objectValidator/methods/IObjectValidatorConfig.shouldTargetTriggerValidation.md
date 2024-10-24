###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObjectValidatorConfig\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidatorConfig) / shouldTargetTriggerValidation method

```ts
shouldTargetTriggerValidation(
  target: TValidatable,
  changedProperties: readonly (keyof TValidatable)[]
): boolean
```

Source reference: [`src/validation/objectValidator/ObjectValidator.ts:18`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/ObjectValidator.ts#L18).

### Parameters

* **target**: _TValidatable_

* **changedProperties**: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) ([`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) _TValidatable_)[]

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)