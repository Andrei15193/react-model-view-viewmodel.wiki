###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionReorderedEvent\<TSubject, TItem\> interface

A specialized event for subscribing and unsubscribing from collection reordering events.

Extends [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TSubject_, [ICollectionReorder](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder)\<_TItem_\>\>.

```ts
interface ICollectionReorderedEvent<TSubject, TItem>
    extends IEvent<TSubject, ICollectionReorder<TItem>>
```

Source reference: [`src/collections/observableCollections/ICollectionReorderedEvent.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionReorderedEvent.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the collection contains.