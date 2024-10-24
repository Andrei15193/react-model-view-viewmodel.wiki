###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyObservableSet\<TItem\> interface

Represents a read-only observable set based on the [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set) interface.

Extends [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\>, [ISetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)\<_TItem_\>, [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged), [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.

```ts
interface IReadOnlyObservableSet<TItem>
    extends Iterable<TItem>, ISetLike<TItem>, INotifyPropertiesChanged, INotifySetChanged<TItem>
```

Source reference: [`src/collections/observableSet/IReadOnlyObservableSet.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IReadOnlyObservableSet.ts#L9).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.size)** - Gets the number of items in the set.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged.setChanged)** - An event that is raised when the set changed by adding or removing items.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.[iterator])** - Gets an iterator that provides each element in the set.
* **[difference](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.difference)** - Generates a set that contains all items in the current one, but not in the provided collection.
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.entries)** - Gets an iterator that provides each element in the set in an item-item tupple. Items in a set are their own key.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.forEach)** - Iterates over the entire set executing the ``callback`` for each item.
* **[has](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.has)** - Checks whether the provided item is in the set.
* **[intersection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.intersection)** - Generates a set that contains the items contained by both the current and provided collection.
* **[isDisjointFrom](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.isDisjointFrom)** - Checks whether there are no items common in both the current set and the provided collection.
* **[isSubsetOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.isSubsetOf)** - Checks whether all items from the current set are contained by the provided collection.
* **[isSupersetOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.isSupersetOf)** - Checks whether all items from the provided collection are contained by the current set.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.keys)** - Gets an iterator that provides each element in the set, this is an alias for [`IReadOnlyObservableSet.values`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.values)
* **[symmetricDifference](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.symmetricDifference)** - Generates a set that contains all items from both the current and provided collection, but are not contained by both.
* **[toSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.toSet)** - Converts the observable set to a native JavaScript [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set).
* **[union](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.union)** - Generates a set that contains all items from both the current and the provided collection.
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.values)** - Gets an iterator that provides each item in the set.

### Implementations

* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
* [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)