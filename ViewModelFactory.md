###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModelFactory\<TViewModel\> type

Represents a view model factory callback.

```typescript
type ViewModelFactory<TViewModel extends INotifyPropertiesChanged> = () => TViewModel
```

### Template Parameters
* **TViewModel**: the type of view model to create. Must implement [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Returns: _TViewModel_
Returns the new view model instance.