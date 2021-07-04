###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ObservableCollection\<TItem\> class

Represents an observable collection.

Extends: [ReadOnlyObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection), implements [IObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection).


```typescript
class ObservableCollection<TItem> extends ReadOnlyObservableCollection<TItem> implements IObservableCollection<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Constructors
* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.constructor)**: initializes a new instance of the [ObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection) class.

### Methods
* **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.push)**: appends new elements to the end of the collection, and returns the new length of the collection.
* **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.pop)**: removes the last element from the collection and returns it. If the collection is empty, `undefined` is returned.
* **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.unshift)**: inserts new elements at the start of the collection, and returns the new length of the collection.
* **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.shift)**: removes the first element from the collection and returns it. If the collection is empty, `undefined` is returned.
* **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.get)**: gets the item at the provided index.
* **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.set)**: sets the provided item at the provided index.
* **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.splice)**: removes and/or adds elements to the collection and returns the deleted elements.
* **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.clear)**: Clears the contents of the collection and returns the removed items, similar to calling `collection.splice(0)`.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.reset)**: resets the contents of the collection by clearing it and setting the provided items. Returns the new length of the collection. Similar to calling `collection.splice(0, collection.length, ...items)`.