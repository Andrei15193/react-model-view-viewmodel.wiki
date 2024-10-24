###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ICollectionChangedValidationTriggerConfig\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  collection: TCollection,
  collectionChange: ICollectionChange<TItem>
): boolean
```

Source reference: [`src/validation/triggers/CollectionChangedValidationTrigger.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionChangedValidationTrigger.ts#L20).

### Parameters

* **collection**: _TCollection_  
The collection that changed.

* **collectionChange**: [ICollectionChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange)\<_TItem_\>  
The collection change.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)