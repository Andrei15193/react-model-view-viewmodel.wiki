###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / MapItemValidationTrigger\<TKey, TItem\> class

Represents a map item validation trigger. Instead of triggering a validation only when the map changes,
a validation may be triggered by any of the contained items when they themselves change.

This is useful when within the collection there is a field that needs to be unique,
such as a unique name for each item in the collection.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<\[_TKey_, _TItem_\]\>\>.

```ts
class MapItemValidationTrigger<TKey, TItem>
    extends ValidationTrigger<INotifyMapChanged<TKey, TItem> | Iterable<[TKey, TItem]>>
```

Source reference: [`src/validation/triggers/MapItemValidationTrigger.ts:45`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapItemValidationTrigger.ts#L45).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger.constructor)** - Initializes a new instance of the [`MapItemValidationTrigger<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger.subscribeToTarget)** - Subscribes to map and item changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from map and item changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * **MapItemValidationTrigger\<TKey, TItem\>**