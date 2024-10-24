###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyObservableMap\<TKey, TItem\> interface

Represents a read-only observable map based on the [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map) interface.

Extends [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<\[_TKey_, _TItem_\]\>, [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged), [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\>.

```ts
interface IReadOnlyObservableMap<TKey, TItem>
    extends Iterable<[TKey, TItem]>, INotifyPropertiesChanged, INotifyMapChanged<TKey, TItem>
```

Source reference: [`src/collections/observableMap/IReadOnlyObservableMap.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IReadOnlyObservableMap.ts#L9).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Properties

* `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.size)** - Gets the number of entries in the map.
* `inherited` `readonly` **[mapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged.mapChanged)** - An event that is raised when the map changed by adding or removing entries.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[[iterator]](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.[iterator])** - Gets an iterator that provides each element in the map in an key-item tupple.
* **[entries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.entries)** - Gets an iterator that provides each element in the map in an key-item tupple.
* **[forEach](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.forEach)** - Iterates over the entire map executing the ``callback`` for each pair.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.get)** - Looks up provided key and returns the associated item if one exists; otherwise ``undefined``.
* **[has](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.has)** - Checks whether there is a value associated with the provided key.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.keys)** - Gets an iterator that provides each key in the map.
* **[toMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.toMap)** - Converts the observable map to a native JavaScript [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map).
* **[values](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.values)** - Gets an iterator that provides each item in the map.

### Implementations

* [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
* [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)