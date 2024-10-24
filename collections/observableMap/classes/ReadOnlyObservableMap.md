###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ReadOnlyObservableMap\<TKey, TItem\> class

Represents a read-only observable map based on the [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map) interface.

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements [IReadOnlyObservableMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap)\<_TKey_, _TItem_\>.

```ts
class ReadOnlyObservableMap<TKey, TItem>
    extends ViewModel
    implements IReadOnlyObservableMap<TKey, TItem>
```

Source reference: [`src/collections/observableMap/ReadOnlyObservableMap.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ReadOnlyObservableMap.ts#L12).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.constructor)** - Initializes a new instance of the [`ReadOnlyObservableMap<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap) class.

### Properties

* `readonly` **[mapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.mapChanged)** - An event that is raised when the map changed by adding or removing entries.
* **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.size)** - Gets the number of entries in the map.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.[iterator])** - Gets an iterator that provides each element in the map in an key-item tupple.
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.entries)** - Gets an iterator that provides each element in the map in an key-item tupple.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.forEach)** - Iterates over the entire map executing the ``callback`` for each pair.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.get)** - Looks up provided key and returns the associated item if one exists; otherwise ``undefined``.
* **[has](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.has)** - Checks whether there is a value associated with the provided key.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.keys)** - Gets an iterator that provides each key in the map.
* **[toMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.toMap)** - Converts the observable map to a native JavaScript [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map).
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.values)** - Gets an iterator that provides each item in the map.
* `protected` **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.clear)** - Empties the map of all entries.
* `protected` **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.delete)** - Removes the entry having the given given ``key`` from the map.
* `protected` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.set)** - Sets the provided ``item`` at the given ``key``. If there is an entry already exists with the given ``key``, then it is replaced.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * **ReadOnlyObservableMap\<TKey, TItem\>**
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)