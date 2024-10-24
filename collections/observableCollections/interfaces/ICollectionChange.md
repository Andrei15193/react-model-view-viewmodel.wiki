###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionChange\<TItem\> interface

Contains information about items that are added or removed from a collection.

```ts
interface ICollectionChange<TItem>
```

Source reference: [`src/collections/observableCollections/ICollectionChange.ts:5`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionChange.ts#L5).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[addedItems](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange.addedItems)** - The items that were added to the collection.
* `readonly` **[operation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange.operation)** - The operation that was performed
* `readonly` **[removedItems](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange.removedItems)** - The items that were removed from the collection.
* `readonly` **[startIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange.startIndex)** - The start index where the change has happenend.