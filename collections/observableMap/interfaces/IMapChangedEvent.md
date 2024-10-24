###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IMapChangedEvent\<TSubject, TKey, TItem\> interface

A specialized event for subscribing and unsubscribing from map changed events.

Extends [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TSubject_, [IMapChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange)\<_TKey_, _TItem_\>\>.

```ts
interface IMapChangedEvent<TSubject, TKey, TItem>
    extends IEvent<TSubject, IMapChange<TKey, TItem>>
```

Source reference: [`src/collections/observableMap/IMapChangedEvent.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableMap/IMapChangedEvent.ts#L10).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TKey** - The type of keys the map contains.

* **TItem** - The type of items the map contains.