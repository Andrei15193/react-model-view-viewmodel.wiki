###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ReadOnlyObservableSet\<TItem\> class

Represents a read-only observable set based on the [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set) interface.

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements [IReadOnlyObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet)\<_TItem_\>.

```ts
class ReadOnlyObservableSet<TItem>
    extends ViewModel
    implements IReadOnlyObservableSet<TItem>
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L13).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.constructor)** - Initializes a new instance of the [`ReadOnlyObservableSet<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) class.

### Properties

* `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.setChanged)** - An event that is raised when the set changed by adding or removing items.
* **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.size)** - Gets the number of items in the set.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.[iterator])** - Gets an iterator that provides each element in the collection.
* **[difference](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.difference)** - Generates a set that contains all items in the current one, but not in the provided collection.
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.entries)** - Gets an iterator that provides each element in the collection in an item-item tupple. Items in a set are their own key.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.forEach)** - Iterates over the entire collections executing the ``callback`` for each.
* **[has](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.has)** - Checks whether the provided item is in the collection.
* **[intersection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.intersection)** - Generates a set that contains the items contained by both the current and provided collection.
* **[isDisjointFrom](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.isDisjointFrom)** - Checks whether there are no items common in both the current set and the provided collection.
* **[isSubsetOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.isSubsetOf)** - Checks whether all items from the current set are contained by the provided collection.
* **[isSupersetOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.isSupersetOf)** - Checks whether all items from the provided collection are contained by the current set.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.keys)** - Gets an iterator that provides each element in the collection, this is an alias for [`ReadOnlyObservableSet.values`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.values)
* **[symmetricDifference](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.symmetricDifference)** - Generates a set that contains all items from both the current and provided collection, but are not contained by both.
* **[toSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.toSet)** - Converts the observable set to a native JavaScript [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set).
* **[union](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.union)** - Generates a set that contains all items from both the current and the provided collection.
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.values)** - Gets an iterator that provides each item in the collection.
* `protected` **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.add)** - Ensures the provided ``item`` is in the set. There can be at most only one instance of an item in a set at any given time.
* `protected` **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.clear)** - Empties the set of all items.
* `protected` **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.delete)** - Ensures the provided ``item`` is not in the set.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * **ReadOnlyObservableSet\<TItem\>**
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)