###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ObservableMap\<TKey, TItem\> class

Represents an observable map based on the [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map) interface.

Extends [ReadOnlyObservableMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)\<_TKey_, _TItem_\>.  
Implements [IObservableMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableMap)\<_TKey_, _TItem_\>.

```ts
class ObservableMap<TKey, TItem>
    extends ReadOnlyObservableMap<TKey, TItem>
    implements IObservableMap<TKey, TItem>
```

Source reference: [`src/collections/observableMap/ObservableMap.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/ObservableMap.ts#L9).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap.constructor)** - Initializes a new instance of the [`ObservableMap<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap) class.

### Properties

* `inherited` `readonly` **[mapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.mapChanged)** - An event that is raised when the map changed by adding or removing entries.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap.size)** - Gets the number of entries in the map.

### Methods

* `override` **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap.clear)** - Empties the map of all entries.
* `override` **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap.delete)** - Removes the entry having the given given ``key`` from the map.
* `override` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap.set)** - Sets the provided ``item`` at the given ``key``. If there is an entry already exists with the given ``key``, then it is replaced.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * **ObservableMap\<TKey, TItem\>**
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)