###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ObservableSet\<TItem\> class

Represents a read-only observable set based on the [Set](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set) interface.

Extends [ReadOnlyObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)\<_TItem_\>.  
Implements [IObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet)\<_TItem_\>.

```ts
class ObservableSet<TItem>
    extends ReadOnlyObservableSet<TItem>
    implements IObservableSet<TItem>
```

Source reference: [`src/collections/observableSet/ObservableSet.ts:8`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ObservableSet.ts#L8).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet.constructor)** - Initializes a new instance of the [`ObservableSet<TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet) class.

### Properties

* `inherited` **[propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.propertiesChanged)** - An event that is raised when one or more properties may have changed.
* `inherited` `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.setChanged)** - An event that is raised when the set changed by adding or removing items.
* `inherited` **[size](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.size)** - Gets the number of items in the set.

### Methods

* `override` **[add](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet.add)** - Ensures the provided ``item`` is in the set. There can be at most only one instance of an item in a set at any given time.
* `override` **[clear](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet.clear)** - Empties the set of all items.
* `override` **[delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet.delete)** - Ensures the provided ``item`` is not in the set.

### Inheritance Hierarchy

* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
  * [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
    * [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
    * [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
      * [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
  * [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
    * **ObservableSet\<TItem\>**
  * [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
    * [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
  * [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
    * [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
    * [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)