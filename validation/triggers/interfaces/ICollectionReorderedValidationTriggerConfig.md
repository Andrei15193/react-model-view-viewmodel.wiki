###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionReorderedValidationTriggerConfig\<TItem, TCollection\> interface

Represents the collection reordered validation trigger configuration.

```ts
interface ICollectionReorderedValidationTriggerConfig<TItem = unknown, TCollection extends INotifyCollectionReordered<TItem> = INotifyCollectionReordered<TItem>>
```

Source reference: [`src/validation/triggers/CollectionReorderedValidationTrigger.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionReorderedValidationTrigger.ts#L9).

### Generic Parameters

* **TItem** - The type of item the collection contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TCollection** - The collection type that may trigger validations.

  Type constraints: [INotifyCollectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered)\<_TItem_\>.  
  Default value: [INotifyCollectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered)\<_TItem_\>.

### Properties

* `readonly` **[collection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedValidationTriggerConfig.collection)** - Gets the collection that may trigger a validation.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.