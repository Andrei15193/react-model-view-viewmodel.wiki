###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ReadOnlyObservableCollection\<TItem\> class

Represents a read-only observable collection based on the [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) interface.
This can be used both as a wrapper and as a base class for custom observable collections.

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements [IReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection)\<_TItem_\>.

```ts
class ReadOnlyObservableCollection<TItem>
    extends ViewModel
    implements IReadOnlyObservableCollection<TItem>
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:16`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L16).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.constructor)** - Initializes a new instance of the [`ReadOnlyObservableCollection<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) class.

### Properties

* `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionReordered)** - An event that is raised when the collection is reordered.
* **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.length)** - Gets the number of items in the collection.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.[iterator])** - Gets an iterator that provides each element in the collection.
* **[at](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.at)** - Gets the item at the provided index.
* **[concat](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.concat)** - Merges the current collection with the given [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) and returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.entries)** - Gets an iterator that provides index-item pairs for each element in the collection.
* **[every](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.every)** - Checks whether all elements in the collection satisfy a given condition.
* **[filter](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.filter)** - Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing only the items the satisfy the given collection.
* **[find](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.find)** - Returns the first item that satisfies the given condition.
* **[findIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findIndex)** - Returns the index of the first item that satisfies the given condition.
* **[findLast](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findLast)** - Returns the last item that satisfies the given condition.
* **[findLastIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findLastIndex)** - Returns the index of the last item that satisfies the given condition.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.forEach)** - Iterates over the entire collections executing the ``callback`` for each.
* **[includes](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.includes)** - Checks whether the provided item is in the collection.
* **[indexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.indexOf)** - Returns the first index of an item, or ``-1`` if none can be found.
* **[join](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.join)** - Aggregates the contained items into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) placing the provided ``separator`` between them.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.keys)** - Gets an iterator that provides the indexes for each element in the collection.
* **[lastIndexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.lastIndexOf)** - Returns the last index of an item, or ``-1`` if none can be found.
* **[map](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.map)** - Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) constructed by mapping each item in the collection.
* **[reduce](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reduce)** - Reduces the collection to a single item.
* **[reduceRight](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reduceRight)** - Reduces the collection to a single item iterating the collection from end to start.
* **[slice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.slice)** - Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements starting at the provided ``start`` index up to, but not including, the provided ``end`` index.
* **[some](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.some)** - Checks whether some elements in the collection satisfy a given condition.
* **[toArray](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toArray)** - Converts the observable collection to a native JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).
* **[toReversed](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toReversed)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in reverse order.
* **[toSorted](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toSorted)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in ascending order.
* **[toSpliced](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toSpliced)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the spliced items of the collection.
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.values)** - Gets an iterator that provides each element in the collection.
* **[with](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.with)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements from the collection and having the one at the provided index replaced with the provided value.
* `protected` **[copyWithin](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.copyWithin)** - Copies items inside the collection overwriting existing ones.
* `protected` **[fill](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.fill)** - Fills the collection with the provided ``item``.
* `protected` **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.get)** - Gets the item at the provided index.
* `protected` **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.pop)** - Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `protected` **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.push)** - Appends new elements to the end of the collection, and returns the new length of the collection.
* `protected` **[reverse](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reverse)** - Reverses the items in the collections and returns the observable collection.
* `protected` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.set)** - Sets the provided item at the provided index.
* `protected` **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.shift)** - Removes the first element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `protected` **[sort](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.sort)** - Reverses the items in the collections and returns the observable collection.
* `protected` **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.splice)** - Removes and/or adds elements to the collection and returns the deleted elements.
* `protected` **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.unshift)** - Inserts new elements at the start of the collection, and returns the new length of the collection.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * **ReadOnlyObservableCollection\<TItem\>**
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)

### See also

* [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)