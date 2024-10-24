###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / SetItemValidationTrigger\<TItem\> class

Represents a set item validation trigger. Instead of triggering a validation only when the set changes,
a validation may be triggered by any of the contained items when they themselves change.

This is useful when within the collection there is a field that needs to be unique,
such as a unique name for each item in the collection.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\>\>.

```ts
class SetItemValidationTrigger<TItem>
    extends ValidationTrigger<INotifySetChanged<TItem> | Iterable<TItem>>
```

Source reference: [`src/validation/triggers/SetItemValidationTrigger.ts:42`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetItemValidationTrigger.ts#L42).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger.constructor)** - Initializes a new instance of the [`SetItemValidationTrigger<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger.subscribeToTarget)** - Subscribes to set and item changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from set and item changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * **SetItemValidationTrigger\<TItem\>**
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)