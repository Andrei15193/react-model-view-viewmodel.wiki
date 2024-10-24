###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionItemValidationTriggerConfig\<TItem\> interface

Represents the collection item validation trigger configuration.

```ts
interface ICollectionItemValidationTriggerConfig<TItem>
```

Source reference: [`src/validation/triggers/CollectionItemValidationTrigger.ts:17`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionItemValidationTrigger.ts#L17).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[collection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig.collection)** - Gets the collection containing the items that may trigger validation.
* `readonly` **[validationTriggerSelector](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig.validationTriggerSelector)** - Gets the selector that provides the individual validation triggers for each item.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.