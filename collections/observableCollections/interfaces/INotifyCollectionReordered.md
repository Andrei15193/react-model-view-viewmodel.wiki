###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyCollectionReordered\<TItem\> interface

Notifies when a collection has its items reordered. Adding and removing items is handled through the [`INotifyCollectionChanged<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged) interface.
A core interface for observable collections. Components can react to this and display the new value as a consequence.

Any collection change can be reduced to [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice),
event handlers can splice entire mapped collections to get all items in the same order.

Additionally, event handlers receive all the necessary information about how each item has moved inside the collection making it easy to
add animations when it happens.

```ts
interface INotifyCollectionReordered<TItem>
```

Source reference: [`src/collections/observableCollections/INotifyCollectionReordered.ts:15`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0/src/collections/observableCollections/INotifyCollectionReordered.ts#L15).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered.collectionReordered)** - An event that is raised when the collection changed.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)