###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / FormCollection\<TForm, TValidationError\> class

Represents a configurable observable collection of forms. Callbacks can be configured for setting up individual
form sections for cases where validation and other aspects are based on the state of an entity or the form itself.

Extends [ReadOnlyFormCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)\<_TForm_, _TValidationError_\>.  
Implements [IFormCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormCollection)\<_TForm_, _TValidationError_\>.

```ts
class FormCollection<TForm extends Form<TValidationError>, TValidationError = string>
    extends ReadOnlyFormCollection<TForm, TValidationError>
    implements IFormCollection<TForm, TValidationError>
```

Source reference: [`src/forms/FormCollection.ts:14`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/FormCollection.ts#L14).

### Generic Parameters

* **TForm** - The concrete type of the form.

  Type constraints: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.constructor)** - Initializes a new instance of the [`FormCollection<TForm, TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection) class.

### Properties

* `override` **[length](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.length)** - Gets or sets the number of items in the collection.
* `inherited` `readonly` **[collectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.collectionChanged)** - An event that is raised when the collection changed by adding or removing items.
* `inherited` `readonly` **[collectionReordered](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.collectionReordered)** - An event that is raised when the collection is reordered.
* `inherited` **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.error)** - Gets or sets the error message when the object is invalid.
* `inherited` **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.isInvalid)** - A flag indicating whether the object is invalid.
* `inherited` **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.isValid)** - A flag indicating whether the object is valid.
* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[validation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection.validation)** - Gets the validation configuration for the form. Fields have their own individual validation config as well.

### Methods

* `override` **[copyWithin](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.copyWithin)** - Copies items inside the collection overwriting existing ones.
* `override` **[fill](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.fill)** - Fills the collection with the provided ``item``.
* `override` **[get](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.get)** - Gets the item at the provided index.
* `override` **[pop](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.pop)** - Removes the last element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `override` **[push](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.push)** - Appends new elements to the end of the collection, and returns the new length of the collection.
* `override` **[reverse](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.reverse)** - Reverses the items in the collections and returns the observable collection..
* `override` **[set](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.set)** - Sets the provided item at the provided index.
* `override` **[shift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.shift)** - Removes the first element from the collection and returns it. If the collection is empty, ``undefined`` is returned.
* `override` **[sort](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.sort)** - Reverses the items in the collections and returns the observable collection.
* `override` **[splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.splice)** - Removes and/or adds elements to the collection and returns the deleted elements.
* `override` **[unshift](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection.unshift)** - Inserts new elements at the start of the collection, and returns the new length of the collection.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * **FormCollection\<TForm, TValidationError\>**
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)

### See also

* [`Form<TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)