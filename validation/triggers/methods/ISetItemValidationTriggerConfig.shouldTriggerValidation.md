###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ISetItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  item: TItem
): boolean
```

Source reference: [`src/validation/triggers/SetItemValidationTrigger.ts:30`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetItemValidationTrigger.ts#L30).

### Parameters

* **item**: _TItem_  
The item that changed which may trigger a validation.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)