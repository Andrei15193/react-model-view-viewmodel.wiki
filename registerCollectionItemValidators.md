###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / registerCollectionItemValidators\<TItem, TValidatableViewModel\> function

Registers and applies the provided validators to each item and returns a clean-up callback.

The validators are applies one after the other until the first one returns an error message (a value different from [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)).

Whenever a property has changed (except for [error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error), [isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid) and [isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)) on the validatable, a new validation is performed just on that item and not the entire collection. This is useful when items have individual validation rules (e.g.: required value).

```typescript
function registerCollectionItemValidators<TItem, TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(collection: IReadOnlyObservableCollection<TItem>, selector: ValidatableSelectorCallback<TItem, TValidatableViewModel>, validators: readonly CollectionItemValidatorCallback<TValidatableViewModel, TItem>[]): UnsubscribeCallback
function registerCollectionItemValidators<TItem, TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>(collection: IReadOnlyObservableCollection<TItem>, selector: ValidationConfigSelectorCallback<TItem, TValidatableViewModel>, validators: readonly CollectionItemValidatorCallback<TValidatableViewModel, TItem>[]): UnsubscribeCallback
```

### Template Parameters
* **TItem**: the type of object the collection contains.
* **TValidatableViewModel**: the type of validatable objects that are registered for validation. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **collection**: [IReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection)\<_TItem_\>, the collection to watch, validators are registered for each item. When the collection changes all subscriptions and unsubscriptions are done accordingly.
*
  * **selector**: [ValidatableSelectorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatableSelectorCallback)\<_TItem_, _TValidatableViewModel_\>, a callback that selects a validatable from each item. The returned value must be the same for each item in particular in order to properly unsubscribe the event handlers.
  * **selector**: [ValidationConfigSelectorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationConfigSelectorCallback)\<_TItem_, _TValidatableViewModel_\>, a callback that selects a validation config from each item. The returned target and triggers must be the same for each item in particular in order to properly unsubscribe the event handlers.
* **validators**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[CollectionItemValidatorCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidatorCallback)\<_TValidatableViewModel_, _TItem_\>\>, the callback validators that handle validation for each item.

### Returns: [UnsubscribeCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/UnsubscribeCallback)
Returns a clean-up callback that unsubscribes all event registrations.