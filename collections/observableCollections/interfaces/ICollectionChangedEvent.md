###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionChangedEvent\<TSubject, TItem\> interface

A specialized event for subscribing and unsubscribing from collection changed events.

Extends [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TSubject_, [ICollectionChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange)\<_TItem_\>\>.

```ts
interface ICollectionChangedEvent<TSubject, TItem>
    extends IEvent<TSubject, ICollectionChange<TItem>>
```

Source reference: [`src/collections/observableCollections/ICollectionChangedEvent.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionChangedEvent.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the collection contains.