###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionReorder\<TItem\> interface

Contains information about reordering items in a collection.

```ts
interface ICollectionReorder<TItem>
```

Source reference: [`src/collections/observableCollections/ICollectionReorder.ts:5`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionReorder.ts#L5).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[movedItems](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder.movedItems)** - Gets information about how each item was moved within the collection.
* `readonly` **[operation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder.operation)** - Gets the operation that was performed which led to items to be moved