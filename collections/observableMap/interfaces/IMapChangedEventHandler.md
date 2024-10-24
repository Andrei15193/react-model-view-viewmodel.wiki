###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IMapChangedEventHandler\<TSubject, TKey, TItem\> interface

A specialized interface for handling map changed events.

Extends [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, [IMapChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange)\<_TKey_, _TItem_\>\>.

```ts
interface IMapChangedEventHandler<TSubject, TKey, TItem>
    extends IEventHandler<TSubject, IMapChange<TKey, TItem>>
```

Source reference: [`src/collections/observableMap/IMapChangedEventHandler.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IMapChangedEventHandler.ts#L10).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.