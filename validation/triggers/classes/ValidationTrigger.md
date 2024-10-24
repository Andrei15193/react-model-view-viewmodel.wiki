###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidationTrigger\<TTrigger\> class

Represents a validation trigger. Generally, they wrap an observable object and whenever
it changes the [`ValidationTrigger.validationTriggered`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered) event is raised.

This is an abstract class.

```ts
abstract class ValidationTrigger<TTrigger = unknown>
```

Source reference: [`src/validation/triggers/ValidationTrigger.ts:41`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ValidationTrigger.ts#L41).

### Generic Parameters

* **TTrigger** - The concrete type that may trigger validations.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

### Constructors

* `protected` **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.constructor)** - Initializes a new instance of the [`ValidationTrigger<TTrigger>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger) class.

### Properties

* `readonly` **[trigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger)** - Gets the source object that triggers validation.
* `readonly` **[validationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered)** - Gets an event that is raised whenever the source object triggers a validation.

### Methods

* `protected` **[notifyValidationTriggered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.notifyValidationTriggered)** - Raises the [`ValidationTrigger.validationTriggered`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.validationTriggered) event, notifying that a validation should occur.
* `abstract` `protected` **[subscribeToTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.subscribeToTarget)** - A plug-in method that handles the actual event subscription to the [`ValidationTrigger.trigger`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger).
* `abstract` `protected` **[unsubscribeFromTarget](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.unsubscribeFromTarget)** - A plug-in method that handles the actual event unsubscription to the [`ValidationTrigger.trigger`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger.trigger).

### Inheritance Hierarchy

* **ValidationTrigger\<TTrigger\>**
  * [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
  * [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
  * [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
  * [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
  * [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
  * [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
  * [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
  * [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)