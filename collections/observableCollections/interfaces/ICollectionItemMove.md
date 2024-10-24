###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ICollectionItemMove\<TItem\> interface

Contains information about the change in the collection.

```ts
interface ICollectionItemMove<TItem>
```

Source reference: [`src/collections/observableCollections/ICollectionReorder.ts:27`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionReorder.ts#L27).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[currentIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentIndex)** - Gets the index of [`ICollectionItemMove.currentItem`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentItem).
* `readonly` **[currentItem](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentItem)** - Gets the item that was placed on [`ICollectionItemMove.currentIndex`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentIndex).
* `readonly` **[previousIndex](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.previousIndex)** - Gets the index from where [`ICollectionItemMove.currentItem`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentItem) was moved.
* `readonly` **[previousItem](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.previousItem)** - Gets the item that was previously at [`ICollectionItemMove.currentIndex`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove.currentIndex).