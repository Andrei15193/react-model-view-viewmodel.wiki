###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IMapChangedValidationTriggerConfig\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  map: TMap,
  mapChange: IMapChange<TKey, TItem>
): boolean
```

Source reference: [`src/validation/triggers/MapChangedValidationTrigger.ts:21`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapChangedValidationTrigger.ts#L21).

### Parameters

* **map**: _TMap_  
The map that changed.

* **mapChange**: [IMapChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange)\<_TKey_, _TItem_\>  
The map change.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)