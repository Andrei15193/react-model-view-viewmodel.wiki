###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModel class

Represents a base view model class providing core features.

Implements [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

This is an abstract class.

```typescript
abstract class ViewModel implements INotifyPropertiesChanged
```

### Properties
* **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)**: an event that is raised when one or more properties may have changed.

### Methods
* **[notifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.notifyPropertiesChanged)**: notifies all [propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged) subscribers that the provided property names may have changed.