###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / CollectionChangedValidationTrigger\<TItem, TCollection\> class

Represents a collection changed validation trigger. Whenever the collection changes a validation may be triggered.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<_TCollection_\>.

```ts
class CollectionChangedValidationTrigger<TItem = unknown, TCollection extends INotifyCollectionChanged<TItem> = INotifyCollectionChanged<TItem>>
    extends ValidationTrigger<TCollection>
```

Source reference: [`src/validation/triggers/CollectionChangedValidationTrigger.ts:28`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionChangedValidationTrigger.ts#L28).

### Generic Parameters

* **TItem** - The type of item the collection contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TCollection** - The collection type that may trigger validations.

  Type constraints: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\>.  
  Default value: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\>.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger.constructor)** - Initializes a new instance of the [`CollectionChangedValidationTrigger<TItem, TCollection>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger.subscribeToTarget)** - Subscribes to collection changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from collection changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * **CollectionChangedValidationTrigger\<TItem, TCollection\>**
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)