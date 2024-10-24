###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IFormCollection\<TForm, TValidationError\> interface

Represents a configurable observable collection of forms. Callbacks can be configured for setting up individual
form sections for cases where validation and other aspects are based on the state of an entity or the form itself.

Extends [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\>, [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection)\<_TForm_\>, [IConfigurableFormCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection)\<_TForm_, _TValidationError_\>.

```ts
interface IFormCollection<TForm extends Form<TValidationError>, TValidationError = string>
    extends IValidatable<TValidationError>, IObservableCollection<TForm>, IConfigurableFormCollection<TForm, TValidationError>
```

Source reference: [`src/forms/IFormCollection.ts:13`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/IFormCollection.ts#L13).

### Generic Parameters

* **TForm** - The concrete type of the form section.

  Type constraints: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Properties

* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.collectionReordered)** - An event that is raised when the collection changed.
* `inherited` **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error)** - Gets or sets the error message when the object is invalid.
* `inherited` `readonly` **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.isInvalid)** - A flag indicating whether the object is invalid.
* `inherited` `readonly` **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.isValid)** - A flag indicating whether the object is valid.
* `inherited` **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.length)** - Gets or sets the number of items in the collection.
* `inherited` `readonly` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormCollection.reset)** - Resets the sections collection and all contained items.

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)