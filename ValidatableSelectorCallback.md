###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidatableSelectorCallback\<TItem, TValidatable\> type

Represents a validatable selector callback.

```typescript
type ValidatableSelectorCallback<TItem, TValidatableViewModel extends IValidatable & INotifyPropertiesChanged> = (source: TItem) => TValidatableViewModel
```

### Template Parameters
* **TItem**: the type of items from which to select validatable objects.
* **TValidatableViewModel**: the type of validatable objects that are selected from an item. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **source**: _TItem_, the item from which a validatable is selected.

### Returns: _TValidatable_
Returns a validatable selected from the provided source.