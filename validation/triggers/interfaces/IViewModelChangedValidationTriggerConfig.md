###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IViewModelChangedValidationTriggerConfig\<TViewModel\> interface

Represents the view model validation trigger configuration.

```ts
interface IViewModelChangedValidationTriggerConfig<TViewModel extends INotifyPropertiesChanged = INotifyPropertiesChanged>
```

Source reference: [`src/validation/triggers/ViewModelChangedValidationTrigger.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ViewModelChangedValidationTrigger.ts#L8).

### Generic Parameters

* **TViewModel** - The view model type that may trigger validations.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).  
  Default value: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Properties

* `readonly` **[viewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IViewModelChangedValidationTriggerConfig.viewModel)** - The view model that may trigger a validation.

### Methods

* `optional` **[shouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IViewModelChangedValidationTriggerConfig.shouldTriggerValidation)** - Optional, a guard method which controls when a validation should be triggered.