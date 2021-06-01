###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyCollectionChanged\<TItem\> interface

A core interface for observable collections. Components can react to this and display the new value as a consequence. Similar to [INotifyCollectionChanged](https://docs.microsoft.com/dotnet/api/system.collections.specialized.inotifycollectionchanged) interface in .NET.

```typescript
interface INotifyCollectionChanged<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Properties
* **[colllectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged.colllectionChanged)**: an event that is raised when the collection changed.