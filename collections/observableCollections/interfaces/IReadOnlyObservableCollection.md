###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyObservableCollection\<TItem\> interface

Represents a read-only observable collection based on the [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) interface.

Extends [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\>, [ArrayLike](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Indexed_collections#working_with_array-like_objects)\<_TItem_\>, [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged), [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\>, [INotifyCollectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered)\<_TItem_\>.

```ts
interface IReadOnlyObservableCollection<TItem>
    extends Iterable<TItem>, ArrayLike<TItem>, INotifyPropertiesChanged, INotifyCollectionChanged<TItem>, INotifyCollectionReordered<TItem>
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:11`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L11).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.length)** - Gets the number of items in the collection.
* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered.collectionReordered)** - An event that is raised when the collection changed.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.[iterator])** - Gets an iterator that provides each element in the collection.
* **[at](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.at)** - Gets the item at the provided index.
* **[concat](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.concat)** - Merges the current collection with the given [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) and returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.entries)** - Gets an iterator that provides index-item pairs for each element in the collection.
* **[every](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.every)** - Checks whether all elements in the collection satisfy a given condition.
* **[filter](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.filter)** - Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing only the items the satisfy the given collection.
* **[find](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.find)** - Returns the first item that satisfies the given condition.
* **[findIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.findIndex)** - Returns the index of the first item that satisfies the given condition.
* **[findLast](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.findLast)** - Returns the last item that satisfies the given condition.
* **[findLastIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.findLastIndex)** - Returns the index of the last item that satisfies the given condition.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.forEach)** - Iterates over the entire collections executing the ``callback`` for each.
* **[includes](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.includes)** - Checks whether the provided item is in the collection.
* **[indexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.indexOf)** - Returns the first index of an item, or ``-1`` if none can be found.
* **[join](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.join)** - Aggregates the contained items into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) placing the provided ``separator`` between them.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.keys)** - Gets an iterator that provides the indexes for each element in the collection.
* **[lastIndexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.lastIndexOf)** - Returns the last index of an item, or ``-1`` if none can be found.
* **[map](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.map)** - Creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) constructed by mapping each item in the collection.
* **[reduce](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.reduce)** - Reduces the collection to a single item.
* **[reduceRight](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.reduceRight)** - Reduces the collection to a single item iterating the collection from end to start.
* **[slice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.slice)** - Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements starting at the provided ``start`` index up to, but not including, the provided ``end`` index.
* **[some](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.some)** - Checks whether some elements in the collection satisfy a given condition.
* **[toArray](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.toArray)** - Converts the observable collection to a native JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).
* **[toReversed](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.toReversed)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in reverse order.
* **[toSorted](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.toSorted)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in ascending order.
* **[toSpliced](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.toSpliced)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the spliced items of the collection.
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.values)** - Gets an iterator that provides each element in the collection.
* **[with](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.with)** - Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements from the collection and having the one at the provided index replaced with the provided value.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)

### See also

* [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)