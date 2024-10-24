###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ICollectionReorderedValidationTriggerConfig\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedValidationTriggerConfig) / shouldTriggerValidation method

Optional, a guard method which controls when a validation should be triggered.

```ts
shouldTriggerValidation(
  collection: TCollection,
  collectionReorder: ICollectionReorder<TItem>
): boolean
```

Source reference: [`src/validation/triggers/CollectionReorderedValidationTrigger.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionReorderedValidationTrigger.ts#L20).

### Parameters

* **collection**: _TCollection_  
The collection that changed.

* **collectionReorder**: [ICollectionReorder](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder)\<_TItem_\>  
The collection reorder information.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)