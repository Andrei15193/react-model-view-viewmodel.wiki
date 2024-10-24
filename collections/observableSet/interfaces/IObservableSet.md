###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObservableSet\<TItem\> interface

Represents an observable set based on the [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set) interface.

Extends [IReadOnlyObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet)\<_TItem_\>.

```ts
interface IObservableSet<TItem>
    extends IReadOnlyObservableSet<TItem>
```

Source reference: [`src/collections/observableSet/IObservableSet.ts:7`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IObservableSet.ts#L7).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.setChanged)** - An event that is raised when the set changed by adding or removing items.
* `inherited` `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.size)** - Gets the number of items in the set.

### Methods

* **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.add)** - Ensures the provided ``item`` is in the set. There can be at most only one instance of an item in a set at any given time.
* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.clear)** - Empties the set of all items.
* **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet.delete)** - Ensures the provided ``item`` is not in the set.

### Implementations

* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)