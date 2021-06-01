###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyPropertiesChanged interface

A core interface for objects that notify subscribers when their properties have changed. Components can react to this and display the new value as a consequence. Similar to [INotifyPropertyChanged](https://docs.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged) interface in .NET.

```typescript
interface INotifyPropertiesChanged
```

### Properties
* **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged)**: an event that is raised when one or more properties may have changed.