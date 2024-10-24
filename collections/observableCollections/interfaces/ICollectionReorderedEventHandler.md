###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionReorderedEventHandler\<TSubject, TItem\> interface

A specialized interface for handling collection reorder events.

Extends [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, [ICollectionReorder](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder)\<_TItem_\>\>.

```ts
interface ICollectionReorderedEventHandler<TSubject, TItem>
    extends IEventHandler<TSubject, ICollectionReorder<TItem>>
```

Source reference: [`src/collections/observableCollections/ICollectionReorderedEventHandler.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionReorderedEventHandler.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the collection contains.

### Methods

* **[handle](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedEventHandler.handle)** - The method that handles the event.