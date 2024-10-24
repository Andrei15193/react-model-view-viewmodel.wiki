###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IMapItemValidationTriggerConfig\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  item: TItem
): boolean
```

Source reference: [`src/validation/triggers/MapItemValidationTrigger.ts:32`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapItemValidationTrigger.ts#L32).

### Parameters

* **item**: _TItem_  
The item that changed which may trigger a validation.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)