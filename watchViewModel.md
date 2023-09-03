###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / watchViewModel\<TViewModel\> hook

----

### DEPRECATED!

In future versions this hook will be removed, switch to [useViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModel).

----

Watches the view model for changes, requesting a render when it does. The view model and watched properties are part of the hook dependencies.

```typescript
function watchViewModel<TViewModel extends INotifyPropertiesChanged>(viewModel: TViewModel, watchedProperties?: readonly (keyof TViewModel)[])
```

### Template Parameters
* **TViewModel**: the type of view model to watch. Must implement [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **viewModel**: _TViewModel_, The view model to change, a view model is any object that implements [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).
* **watchedProperties**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<``keyof`` _TViewModel_\>, optional, a render will be requested when only one of these properties has changed.