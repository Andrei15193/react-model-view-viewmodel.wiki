###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useViewModelType\<TViewModel\> hook

----

### DEPRECATED!

In future versions this hook will be removed, switch to [useViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModel).

----

Ensures a unique instance per component of the given type is created and watches the view model for changes. Returns the view model instance.

```typescript
function useViewModelType<TViewModel extends INotifyPropertiesChanged>(viewModelType: ViewModelType<TViewModel>, watchedProperties?: readonly (keyof TViewModel)[]): TViewModel
```

### Template Parameters
* **TViewModel**: the type of view model to create. Must implement [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **viewModelType**: [ViewModelType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelType)\<_TViewModel_\>, the view model type to initialize.
* **watchedProperties**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<``keyof`` _TViewModel_\>, optional, a render will be requested when only one of these properties has changed.

### Returns: _TViewModel_
Returns the initialized view model instance, unique per component lifecycle.