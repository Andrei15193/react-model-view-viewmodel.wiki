###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModel class

Represents a base view model class providing core features.

Implements [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

This is an abstract class.

```ts
abstract class ViewModel
    implements INotifyPropertiesChanged
```

Source reference: [`src/viewModels/ViewModel.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/viewModels/ViewModel.ts#L8).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.constructor)** - Initializes a new instance of the [`ViewModel`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel) class.

### Properties

* **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* `protected` **[notifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.notifyPropertiesChanged)** - Notifies all observers that the provided properties may have changed.

### Inheritance Hierarchy

* **ViewModel**
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)