###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetChangedEventHandler\<TSubject, TItem\> interface

A specialized interface for handling set changed events.

Extends [IEventHandler](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)\<_TSubject_, [ISetChange](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange)\<_TItem_\>\>.

```ts
interface ISetChangedEventHandler<TSubject, TItem>
    extends IEventHandler<TSubject, ISetChange<TItem>>
```

Source reference: [`src/collections/observableSet/ISetChangedEventHandler.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ISetChangedEventHandler.ts#L9).

### Generic Parameters

* **TSubject** - The type of object that raises the event.

* **TItem** - The type of items the set contains.