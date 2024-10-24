###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / SetChangedValidationTrigger\<TItem, TSet\> class

Represents a set changed validation trigger. Whenever the set changes a validation may be triggered.

Extends [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<_TSet_\>.

```ts
class SetChangedValidationTrigger<TItem = unknown, TSet extends INotifySetChanged<TItem> = INotifySetChanged<TItem>>
    extends ValidationTrigger<TSet>
```

Source reference: [`src/validation/triggers/SetChangedValidationTrigger.ts:28`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetChangedValidationTrigger.ts#L28).

### Generic Parameters

* **TItem** - The type of items the set contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TSet** - The set type that may trigger validations.

  Type constraints: [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.  
  Default value: [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger.constructor)** - Initializes a new instance of the [`SetChangedValidationTrigger<TItem, TSet>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger) class.

### Properties

* `inherited` `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `inherited` `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `override` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger.subscribeToTarget)** - Subscribes to set changes.
* `override` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger.unsubscribeFromTarget)** - Unsubscribes from set changes.

### Inheritance Hierarchy

* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * **SetChangedValidationTrigger\<TItem, TSet\>**
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)