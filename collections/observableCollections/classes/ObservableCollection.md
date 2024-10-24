###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ObservableCollection\<TItem\> class

Represents an observable collection based on the [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) interface.

Extends [ReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)\<_TItem_\>.  
Implements [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection)\<_TItem_\>.

```ts
class ObservableCollection<TItem>
    extends ReadOnlyObservableCollection<TItem>
    implements IObservableCollection<TItem>
```

Source reference: [`src/collections/observableCollections/ObservableCollection.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ObservableCollection.ts#L9).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.constructor)** - Initializes a new instance of the [`ObservableCollection<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) class.

### Properties

* `override` **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.length)** - Gets or sets the number of items in the collection.
* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionReordered)** - An event that is raised when the collection is reordered.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* `override` **[copyWithin](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.copyWithin)** - Copies items inside the collection overwriting existing ones.
* `override` **[fill](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.fill)** - Fills the collection with the provided ``item``.
* `override` **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.get)** - Gets the item at the provided index.
* `override` **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.pop)** - Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `override` **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.push)** - Appends new elements to the end of the collection, and returns the new length of the collection.
* `override` **[reverse](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.reverse)** - Reverses the items in the collections and returns the observable collection..
* `override` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.set)** - Sets the provided item at the provided index.
* `override` **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.shift)** - Removes the first element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `override` **[sort](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.sort)** - Reverses the items in the collections and returns the observable collection.
* `override` **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.splice)** - Removes and/or adds elements to the collection and returns the deleted elements.
* `override` **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.unshift)** - Inserts new elements at the start of the collection, and returns the new length of the collection.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * **ObservableCollection\<TItem\>**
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