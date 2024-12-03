###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyCollectionChanged\<TItem\> interface

Notifies when a collection has items added or removed to it. Item reordering is handled through the [`INotifyCollectionReordered<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered) interface.

Any collection change can be reduced to [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice),
event handlers receive all the relevant information to easily reproduce the operation on mapped collections.

```ts
interface INotifyCollectionChanged<TItem>
```

Source reference: [`src/collections/observableCollections/INotifyCollectionChanged.ts:11`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.1/src/collections/observableCollections/INotifyCollectionChanged.ts#L11).

### Generic Parameters

* **TItem** - The type of items the collection contains.

### Properties

* `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)