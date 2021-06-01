###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IObservableCollection\<TItem\> interface

Represents an observable collection based on the array interface.

Extends [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection).

```typescript
interface IObservableCollection<TItem> extends IReadOnlyObservableCollection<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Methods
* **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.push)**: Appends new elements to the end of the collection, and returns the new length of the collection.
* **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.pop)**: Removes the last element from the collection and returns it. If the collection is empty, undefined is returned.
* **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.unshift)**: Inserts new elements at the start of the collection, and returns the new length of the collection.
* **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.shift)**: Removes the first element from the collection and returns it. If the collection is empty, undefined is returned.
* **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.splice)**: Removes elements from the collection and returns the deleted elements.
* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.clear)**: Clears the contents of the collection, similar to calling ``splice(0, collection.length)``.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.reset)**: Resets the contents of the collection by clearing it and setting the provided items.