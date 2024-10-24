###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / isViewModel function

Checkes whether the provided instance is a view model (implements [`INotifyPropertiesChanged`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged)).

```ts
function isViewModel<TViewModel extends INotifyPropertiesChanged = INotifyPropertiesChanged>(
  maybeViewModel: any
): maybeViewModel is TViewModel
```

Source reference: [`src/viewModels/isViewModel.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/isViewModel.ts#L10).

### Generic Parameters

* **TViewModel** - The type of view model to check, defaults to [`INotifyPropertiesChanged`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).  
  Default value: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters

* **maybeViewModel**: [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)  
The value to check if is a view model.

### Returns: `maybeViewModel` is _TViewModel_

Returns ``true`` if the provided instance implements [`INotifyPropertiesChanged`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged); otherwise ``false``.