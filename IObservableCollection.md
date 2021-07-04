###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObservableCollection\<TItem\> interface

Represents an observable collection based on the array interface.

Extends [IReadOnlyObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection).

```typescript
interface IObservableCollection<TItem> extends IReadOnlyObservableCollection<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Methods
* **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.push)**: appends new elements to the end of the collection, and returns the new length of the collection.
* **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.pop)**: removes the last element from the collection and returns it. If the collection is empty, undefined is returned.
* **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.unshift)**: inserts new elements at the start of the collection, and returns the new length of the collection.
* **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.shift)**: removes the first element from the collection and returns it. If the collection is empty, undefined is returned.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.get)**: gets the item at the provided ``index``.
* **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.set)**: sets the provided ``item`` at the provided ``index``.
* **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.splice)**: removes and/or adds elements to the collection and returns the deleted elements.
* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.clear)**: clears the contents of the collection and returns the removed items, similar to calling ``splice(0, collection.length)``.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.reset)**: resets the contents of the collection by clearing it and setting the provided items. Returns the new length of the collection.