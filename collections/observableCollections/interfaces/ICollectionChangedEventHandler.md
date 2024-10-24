###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionChangedEventHandler\<TSubject, TItem\> interface

A specialized interface for handling collection changed events.

Extends [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, [ICollectionChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange)\<_TItem_\>\>.

```ts
interface ICollectionChangedEventHandler<TSubject, TItem>
    extends IEventHandler<TSubject, ICollectionChange<TItem>>
```

Source reference: [`src/collections/observableCollections/ICollectionChangedEventHandler.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionChangedEventHandler.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the collection contains.