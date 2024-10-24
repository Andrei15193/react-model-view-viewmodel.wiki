###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / MapChangedValidationTrigger\<TKey, TItem, TMap\> class

Represents a map changed validation trigger. Whenever the map changes a validation may be triggered.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<_TMap_\>.

```ts
class MapChangedValidationTrigger<TKey = unknown, TItem = unknown, TMap extends INotifyMapChanged<TKey, TItem> = INotifyMapChanged<TKey, TItem>>
    extends ValidationTrigger<TMap>
```

Source reference: [`src/validation/triggers/MapChangedValidationTrigger.ts:30`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/MapChangedValidationTrigger.ts#L30).

### Generic Parameters

* **TKey** - The type of keys the map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TItem** - The type of items the map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TMap** - The map type that may trigger validations.

  Type constraints: [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.  
  Default value: [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger.constructor)** - Initializes a new instance of the [`MapChangedValidationTrigger<TKey, TItem, TMap>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger.subscribeToTarget)** - Subscribes to map changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from map changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * **MapChangedValidationTrigger\<TKey, TItem, TMap\>**
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)