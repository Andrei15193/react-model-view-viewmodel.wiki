###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObservableCollection\<TItem\> interface

Represents an observable collection based on the [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) interface.

Extends [IReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection)\<_TItem_\>.

```ts
interface IObservableCollection<TItem>
    extends IReadOnlyObservableCollection<TItem>
```

Source reference: [`src/collections/observableCollections/IObservableCollection.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IObservableCollection.ts#L8).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.length)** - Gets or sets the number of items in the collection.
* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.collectionReordered)** - An event that is raised when the collection changed.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[copyWithin](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.copyWithin)** - Copies items inside the collection overwriting existing ones.
* **[fill](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.fill)** - Fills the collection with the provided ``item``.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.get)** - Gets the item at the provided index.
* **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.pop)** - Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.push)** - Appends new elements to the end of the collection, and returns the new length of the collection.
* **[reverse](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.reverse)** - Reverses the items in the collections and returns the observable collection.
* **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.set)** - Sets the provided item at the provided index.
* **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.shift)** - Removes the first element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* **[sort](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.sort)** - Reverses the items in the collections and returns the observable collection.
* **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.splice)** - Removes and/or adds elements to the collection and returns the deleted elements.
* **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.unshift)** - Inserts new elements at the start of the collection, and returns the new length of the collection.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)

### See also

* [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)