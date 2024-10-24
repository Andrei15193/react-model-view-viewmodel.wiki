###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ReadOnlyFormCollection\<TForm, TValidationError\> class

Represents a configurable read-only observable collection of form sections. Callbacks can be configured for setting
up individual form sections for cases where validation and other aspects are based on the state of an entity or the
form itself.

Extends [ReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)\<_TForm_\>.  
Implements [IReadOnlyFormCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyFormCollection)\<_TForm_, _TValidationError_\>, [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)\<_TValidationError_\>.

```ts
class ReadOnlyFormCollection<TForm extends Form<TValidationError>, TValidationError = string>
    extends ReadOnlyObservableCollection<TForm>
    implements IReadOnlyFormCollection<TForm, TValidationError>, IValidatable<TValidationError>
```

Source reference: [`src/forms/ReadOnlyFormCollection.ts:16`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/ReadOnlyFormCollection.ts#L16).

### Generic Parameters

* **TForm** - The concrete type of the form section.

  Type constraints: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.constructor)** - Initializes a new instance of the [`ReadOnlyFormCollection<TForm, TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection) class.

### Properties

* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.error)** - Gets or sets the error message when the object is invalid.
* **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.isInvalid)** - A flag indicating whether the object is invalid.
* **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.isValid)** - A flag indicating whether the object is valid.
* `readonly` **[validation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.validation)** - Gets the validation configuration for the form. Fields have their own individual validation config as well.
* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.collectionReordered)** - An event that is raised when the collection is reordered.
* `inherited` **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.length)** - Gets the number of items in the collection.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection.propertiesChanged)** - An event that is raised when one or more properties may have changed.

### Methods

* **[clearItemSetups](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.clearItemSetups)** - Clears all setup callbacks and resets all existing form sections.
* **[reset](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.reset)** - Resets the form, contained fields and sections to their initial configuration.
* **[withItemSetup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.withItemSetup)** - Configures the provided ``setupCallback`` and applies it on all existing form sections within the collection
* **[withoutItemSetup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.withoutItemSetup)** - Removes the provided ``setupCallback`` and no longer applies it to form sections that are added, all existing
* `protected` **[onSectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.onSectionChanged)** - Invoked when a section's properies change, this is a plugin method through which notification propagation can be made with ease.
* `protected` **[onShouldTriggerValidation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.onShouldTriggerValidation)** - Invoked when the current instance's properties change, this is a plugin method to help reduce validations when changes do not

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * **ReadOnlyFormCollection\<TForm, TValidationError\>**
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)