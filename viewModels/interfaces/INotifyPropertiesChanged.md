###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifyPropertiesChanged interface

A core interface for objects that notify subscribers when their properties have changed. Components can react to this and display the new value as a consequence.

```ts
interface INotifyPropertiesChanged
```

Source reference: [`src/viewModels/INotifyPropertiesChanged.ts:6`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0/src/viewModels/INotifyPropertiesChanged.ts#L6).

### Properties

* `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
* [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
* [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
* [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)