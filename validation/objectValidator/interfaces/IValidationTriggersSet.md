###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IValidationTriggersSet interface

Represents a validation trigger set. Triggers are only added once to avoid double validation.

Extends [IObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet)\<[WellKnownValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger) | [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\>.

```ts
interface IValidationTriggersSet
    extends IObservableSet<WellKnownValidationTrigger | ValidationTrigger>
```

Source reference: [`src/validation/objectValidator/IObjectValidator.ts:39`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/IObjectValidator.ts#L39).

### Properties

* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.setChanged)** - An event that is raised when the set changed by adding or removing items.
* `inherited` `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.size)** - Gets the number of items in the set.

### Methods

* **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationTriggersSet.add)** - Ensures the given trigger is in the set.