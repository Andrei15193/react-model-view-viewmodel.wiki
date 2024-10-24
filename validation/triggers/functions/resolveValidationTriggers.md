###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / resolveValidationTriggers function

Resolves the given well-known validation trigger to concrete ones.

```ts
function resolveValidationTriggers(
  validationTrigger: WellKnownValidationTrigger | ValidationTrigger<unknown>
): readonly ValidationTrigger[]
```

Source reference: [`src/validation/triggers/resolveValidationTriggers.ts:16`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/resolveValidationTriggers.ts#L16).

### Parameters

* **validationTrigger**: [WellKnownValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger) | [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)\>  
The well-known validation trigger to interpret.

### Returns: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)[]

Returns a set of concrete validation triggers that correspond to the given well-known one.