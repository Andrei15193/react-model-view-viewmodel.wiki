###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / resolveAllValidationTriggers function

Resolves the given well-known validation triggers to concrete ones.

```ts
function resolveAllValidationTriggers(
  validationTriggers: ValidationTriggerSet
): readonly ValidationTrigger[]
```

Source reference: [`src/validation/triggers/resolveAllValidationTriggers.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/resolveAllValidationTriggers.ts#L10).

### Parameters

* **validationTriggers**: [ValidationTriggerSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTriggerSet)  
The well-known validation triggers to interpret.

### Returns: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)[]

Returns a set of concrete validation triggers that correspond to the given well-known ones.