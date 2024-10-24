###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyMapChanged\<TKey, TItem\> interface

Notifies when a map has items added or removed to it.

```ts
interface INotifyMapChanged<TKey, TItem>
```

Source reference: [`src/collections/observableMap/INotifyMapChanged.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/INotifyMapChanged.ts#L8).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Properties

* `readonly` **[mapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged.mapChanged)** - An event that is raised when the map changed by adding or removing entries.

### Implementations

* [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
* [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)