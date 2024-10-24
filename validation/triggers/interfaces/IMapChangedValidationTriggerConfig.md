###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IMapChangedValidationTriggerConfig\<TKey, TItem, TMap\> interface

Represents the map changed validation trigger configuration.

```ts
interface IMapChangedValidationTriggerConfig<TKey = unknown, TItem = unknown, TMap extends INotifyMapChanged<TKey, TItem> = INotifyMapChanged<TKey, TItem>>
```

Source reference: [`src/validation/triggers/MapChangedValidationTrigger.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapChangedValidationTrigger.ts#L10).

### Generic Parameters

* **TKey** - The type of keys the map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TItem** - The type of items the map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TMap** - The map type that may trigger validations.

  Type constraints: [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.  
  Default value: [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.

### Properties

* `readonly` **[map](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedValidationTriggerConfig.map)** - Gets the map that may trigger a validation.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.