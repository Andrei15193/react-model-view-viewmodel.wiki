###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IMapItemValidationTriggerConfig\<TKey, TItem\> interface

Represents the map item validation trigger configuration.

```ts
interface IMapItemValidationTriggerConfig<TKey, TItem>
```

Source reference: [`src/validation/triggers/MapItemValidationTrigger.ts:18`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapItemValidationTrigger.ts#L18).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Properties

* `readonly` **[map](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig.map)** - Gets the map containing the items that may trigger validation.
* `readonly` **[validationTriggerSelector](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig.validationTriggerSelector)** - Gets the selector that provides the individual validation triggers for each item.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.