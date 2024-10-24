###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IValidationTriggersSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationTriggersSet) / add method

Ensures the given trigger is in the set.

```ts
add<TKey = unknown, TItem = unknown>(
  trigger: ValidationTrigger<unknown> | WellKnownValidationTrigger<TKey, TItem>
): this
```

Source reference: [`src/validation/objectValidator/IObjectValidator.ts:45`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/IObjectValidator.ts#L45).

### Generic Parameters

* **TKey**

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TItem**

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

### Parameters

* **trigger**: [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)\> | [WellKnownValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger)\<_TKey_, _TItem_\>  
The validation trigger to add.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

Returns the current validation trigger set.