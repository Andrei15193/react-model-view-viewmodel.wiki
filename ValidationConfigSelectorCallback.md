###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidationConfigSelectorCallback\<TItem, TValidatable\> type

Represents a validation config selector callback.

```typescript
type ValidationConfigSelectorCallback<TItem, TValidatableViewModel extends IValidatable & INotifyPropertiesChanged> = (source: TItem) => IValidationConfig<TValidatableViewModel>
```

### Template Parameters
* **TItem**: the type of items from which to select validatable objects.
* **TValidatableViewModel**: the type of validatable objects that are selected from an item as part of the validation config. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **source**: _TItem_, the item from which a validation config is selected.

### Returns: [IValidationConfig](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig)\<_TValidatable_\>
Returns a validation config selected from the provided source.