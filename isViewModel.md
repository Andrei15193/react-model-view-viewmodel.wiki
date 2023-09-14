###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / isViewModel\<TViewModel\> function

Checkes whether the provided instance is a view model (implements [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged)).

```typescript
function isViewModel<TViewModel extends INotifyPropertiesChanged = INotifyPropertiesChanged>(maybeViewModel: any): maybeViewModel is TViewModel
```

### Template Parameters
* **TViewModel**: the type of view model to check. Must implement [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters
* **maybeViewModel**: _any_, the value to check if is a view model.

### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Returns `true` if the provided instance implements [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged); otherwise `false`.