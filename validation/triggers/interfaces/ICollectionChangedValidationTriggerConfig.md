###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionChangedValidationTriggerConfig\<TItem, TCollection\> interface

Represents the collection changed validation trigger configuration.

```ts
interface ICollectionChangedValidationTriggerConfig<TItem = unknown, TCollection extends INotifyCollectionChanged<TItem> = INotifyCollectionChanged<TItem>>
```

Source reference: [`src/validation/triggers/CollectionChangedValidationTrigger.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionChangedValidationTrigger.ts#L9).

### Generic Parameters

* **TItem** - The type of item the collection contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TCollection** - The collection type that may trigger validations.

  Type constraints: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\>.  
  Default value: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\>.

### Properties

* `readonly` **[collection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedValidationTriggerConfig.collection)** - Gets the collection that may trigger a validation.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.