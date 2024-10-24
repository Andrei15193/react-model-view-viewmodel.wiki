###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetLike\<TItem\> interface

Represents a read-only set-like object based on the [Set-like](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set#set-like_objects) interface.

```ts
interface ISetLike<TItem>
```

Source reference: [`src/collections/observableSet/ISetLike.ts:5`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ISetLike.ts#L5).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `readonly` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike.size)** - Gets the number of items in the collection.

### Methods

* **[has](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike.has)** - Checks whether the provided item is in the collection.
* **[keys](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike.keys)** - Gets an iterator that provides each element in the collection.

### Implementations

* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
* [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)