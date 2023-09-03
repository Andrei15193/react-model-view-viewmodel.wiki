###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ReadOnlyObservableCollection\<TItem\> class

Represents a read-only observable collection which can be used as a base class for custom observable collections as well.

Extends: [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel), implements [IReadOnlyObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection).


```typescript
class ReadOnlyObservableCollection<TItem> extends ViewModel implements IReadOnlyObservableCollection<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Constructors
* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.constructor)**: initializes a new instance of the [ReadOnlyObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) class.

### Properties
* **[itemAdded](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.itemAdded)**: an event that is raised when an item is added to the collection.
* **[itemRemoved](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.itemRemoved)**: an event that is raised when an item is removed from the collection.
* **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionChanged)**: an event that is raised when the collection changed.
* **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.length)**: gets the number of items in the collection.
* **[@unscopables](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection@unscopables)**: Returns an object specifying how properties are handled inside a `with` statement.

### Methods
* **[at](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.at)**: gets the item at the provided index.
* **[concat](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.concat)**: merges the current collection with the given [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)(s) and returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).
* **[join](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.join)**: aggregates the contained items into a [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) placing the provided `separator` between them.
* **[slice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.slice)**: returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements starting at the provided `start` index up to, but not including, the provided `end` index.
* **[indexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.indexOf)**: returns the first index of an item, or `-1` if none can be found.
* **[lastIndexOf](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.lastIndexOf)**: returns the last index of an item, or `-1` if none can be found.
* **[every](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.every)**: checks whether all elements in the collection fulfil a given condition.
* **[some](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.some)**: checks whether some elements in the collection fulfil a given condition.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.forEach)**: executes the given callback for each item in the collection.
* **[map](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.map)**: creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) constructed by mapping each item in the collection using a callback.
* **[filter](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.filter)**: creates a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing only the items for which the provided `predicate` evaluates to `true`.
* **[reduce](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reduce)**: aggregates the collection to a single value.
* **[reduceRight](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reduceRight)**: aggregates the collection to a single value by iterating the collection from end to start.
* **[find](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.find)**: returns the first item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.
* **[findLast](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findLast)**: returns the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.
* **[findIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findIndex)**: returns the index of the first item for which the provided `predicate` evaluated to `true`, if no item can be found then `-1` is returned.
* **[findLastIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.findLastIndex)**: returns the index of the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `-1` is returned.
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.entries)**: returns an [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) iterator containing all the index/item pairs in the collection.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.keys)**: returns an [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) iterator containing all the indexes in the collection.
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.values)**: returns an [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) iterator containing all the items in the collection.
* **[includes](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.includes)**: checks whether the provided item is contained by the collection.
* **[flatMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.flatMap)**: returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) by mapping all items in the collection and the flattening the result by one level.
* **[flat](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.flat)**: returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the flattened sub-arrays by recursively concatenating them.
* **[toReversed](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toReversed)**: Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in reverse order.
* **[toSorted](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toSorted)**: Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in ascending order.
* **[toSpliced](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toSpliced)**: Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the spliced items of the collection.
* **[with](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.with)**: Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the elements from the collection and having the one at the provided index replaced with the provided value.
* **[@iterator](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection@iterator)**: returns an [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) iterator containing all the items in the collection.
* **[toArray](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.toArray)**: Converts the observable collection to a native JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

----

* **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.push)**: appends new elements to the end of the collection, and returns the new length of the collection.
* **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.pop)**: removes the last element from the collection and returns it. If the collection is empty, `undefined` is returned.
* **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.unshift)**: inserts new elements at the start of the collection, and returns the new length of the collection.
* **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.shift)**: removes the first element from the collection and returns it. If the collection is empty, `undefined` is returned.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.get)**: gets the item at the provided index.
* **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.set)**: sets the provided item at the provided index.
* **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.splice)**: removes and/or adds elements to the collection and returns the deleted elements.
* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.clear)**: Clears the contents of the collection and returns the removed items, similar to calling `collection.splice(0)`.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.reset)**: resets the contents of the collection by clearing it and setting the provided items. Returns the new length of the collection. Similar to calling `collection.splice(0, collection.length, ...items)`.