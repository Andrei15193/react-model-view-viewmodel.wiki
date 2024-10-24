###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObservableMap\<TKey, TItem\> interface

Represents an observable map based on the [Map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Map) interface.

Extends [IReadOnlyObservableMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap)\<_TKey_, _TItem_\>.

```ts
interface IObservableMap<TKey, TItem>
    extends IReadOnlyObservableMap<TKey, TItem>
```

Source reference: [`src/collections/observableMap/IObservableMap.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IObservableMap.ts#L8).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Properties

* `inherited` `readonly` **[mapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.mapChanged)** - An event that is raised when the map changed by adding or removing entries.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap.size)** - Gets the number of entries in the map.

### Methods

* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableMap.clear)** - Empties the map of all entries.
* **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableMap.delete)** - Removes the entry having the given given ``key`` from the map.
* **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableMap.set)** - Sets the provided ``item`` at the given ``key``. If there is an entry already exists with the given ``key``, then it is replaced.

### Implementations

* [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)