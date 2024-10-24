###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ISetChangedValidationTriggerConfig\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  set: TSet,
  setChange: ISetChange<TItem>
): boolean
```

Source reference: [`src/validation/triggers/SetChangedValidationTrigger.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetChangedValidationTrigger.ts#L20).

### Parameters

* **set**: _TSet_  
The set that changed.

* **setChange**: [ISetChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange)\<_TItem_\>  
The set change.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)