###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetItemValidationTriggerConfig\<TItem\> interface

Represents the set item validation trigger configuration.

```ts
interface ISetItemValidationTriggerConfig<TItem>
```

Source reference: [`src/validation/triggers/SetItemValidationTrigger.ts:16`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetItemValidationTrigger.ts#L16).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `readonly` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig.set)** - Gets the set containing the items that may trigger validation.
* `readonly` **[validationTriggerSelector](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig.validationTriggerSelector)** - Gets the selector that provides the individual validation triggers for each item.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.