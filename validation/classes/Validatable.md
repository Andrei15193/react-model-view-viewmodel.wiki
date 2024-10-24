###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / Validatable\<TValidationError\> class

Represents a base implementation for a validatable

Extends [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel).  
Implements [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\>.

```ts
class Validatable<TValidationError = string>
    extends ViewModel
    implements IValidatable<TValidationError>
```

Source reference: [`src/validation/Validatable.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/Validatable.ts#L8).

### Generic Parameters

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.constructor)** - Initializes a new instance of the [`Validatable<TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable) class.

### Properties

* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.error)** - Gets or sets the error message when the object is invalid.
* **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.isInvalid)** - A flag indicating whether the object is invalid.
* **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable.isValid)** - A flag indicating whether the object is valid.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * **Validatable\<TValidationError\>**
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)