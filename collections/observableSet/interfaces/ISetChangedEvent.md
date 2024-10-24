###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetChangedEvent\<TSubject, TItem\> interface

A specialized event for subscribing and unsubscribing from set changed events.

Extends [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TSubject_, [ISetChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange)\<_TItem_\>\>.

```ts
interface ISetChangedEvent<TSubject, TItem>
    extends IEvent<TSubject, ISetChange<TItem>>
```

Source reference: [`src/collections/observableSet/ISetChangedEvent.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ISetChangedEvent.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the collection contains.