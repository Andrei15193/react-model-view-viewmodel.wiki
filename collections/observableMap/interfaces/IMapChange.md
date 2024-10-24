###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IMapChange\<TKey, TItem\> interface

Contains information about entries that are added or removed from a map.

```ts
interface IMapChange<TKey, TItem>
```

Source reference: [`src/collections/observableMap/IMapChange.ts:6`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IMapChange.ts#L6).

### Generic Parameters

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.

### Properties

* `readonly` **[addedEntries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange.addedEntries)** - The entries that were added to the set.
* `readonly` **[operation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange.operation)** - The operation that was performed
* `readonly` **[removedEntries](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange.removedEntries)** - The entries that were removed from the set.