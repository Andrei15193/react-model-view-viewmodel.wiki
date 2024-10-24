###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModelFactory\<TViewModel\> alias

Represents a view model factory callback.

```ts
type ViewModelFactory<TViewModel extends INotifyPropertiesChanged | null | undefined>
  = () => TViewModel;
```

Source reference: [`src/hooks/UseViewModelMemo.ts:11`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseViewModelMemo.ts#L11).

### Generic Parameters

* **TViewModel** - The type of view model to create.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined).