###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyCollectionChanged\<TItem\> interface

A core interface for observable collections. Components can react to this and display the new value as a consequence. Similar to [INotifyCollectionChanged](https://docs.microsoft.com/dotnet/api/system.collections.specialized.inotifycollectionchanged) interface in .NET.

```typescript
interface INotifyCollectionChanged<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Properties
* **[itemAdded](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.itemAdded)**: an event that is raised when an item is added to the collection.
* **[itemRemoved](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.itemRemoved)**: an event that is raised when an item is removed from the collection.
* **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.collectionChanged)**: an event that is raised when the collection changed.