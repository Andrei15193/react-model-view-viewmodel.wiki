###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModelChangedValidationTrigger\<TViewModel\> class

Represents a view model validation trigger, whenever the view model changes a validation should occur.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<_TViewModel_\>.

```ts
class ViewModelChangedValidationTrigger<TViewModel extends INotifyPropertiesChanged = INotifyPropertiesChanged>
    extends ValidationTrigger<TViewModel>
```

Source reference: [`src/validation/triggers/ViewModelChangedValidationTrigger.ts:26`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ViewModelChangedValidationTrigger.ts#L26).

### Generic Parameters

* **TViewModel** - The view model type that may trigger validations.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).  
  Default value: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger.constructor)** - Initializes a new instance of the [`ViewModelChangedValidationTrigger<TViewModel>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger.subscribeToTarget)** - Subscribes to view model changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from view model changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * **ViewModelChangedValidationTrigger\<TViewModel\>**
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)