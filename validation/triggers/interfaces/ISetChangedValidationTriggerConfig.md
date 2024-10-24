###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetChangedValidationTriggerConfig\<TItem, TSet\> interface

Represents the set changed validation trigger configuration.

```ts
interface ISetChangedValidationTriggerConfig<TItem = unknown, TSet extends INotifySetChanged<TItem> = INotifySetChanged<TItem>>
```

Source reference: [`src/validation/triggers/SetChangedValidationTrigger.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetChangedValidationTrigger.ts#L9).

### Generic Parameters

* **TItem** - The type of items the set contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TSet** - The set type that may trigger validations.

  Type constraints: [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.  
  Default value: [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.

### Properties

* `readonly` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedValidationTriggerConfig.set)** - Gets the set that may trigger a validation.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.