###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IConfigurableFormCollection\<TSection, TValidationError\> interface

Represents collection of form sections that can be configured. This is useful for cases like having a list of editable items
and neeeding to add validation for each based on the state of an entity or the form itself.

```ts
interface IConfigurableFormCollection<TSection extends Form<TValidationError>, TValidationError = string>
```

Source reference: [`src/forms/IConfigurableFormCollection.ts:18`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0/src/forms/IConfigurableFormCollection.ts#L18).

### Generic Parameters

* **TSection** - The concrete type of the form section.

  Type constraints: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Methods

* **[clearItemSetups](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection.clearItemSetups)** - Clears all setup callbacks and resets all existing form sections.
* **[withItemSetup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection.withItemSetup)** - Configures the provided ``setupCallback`` and applies it on all existing form sections within the collection
* **[withoutItemSetup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection.withoutItemSetup)** - Removes the provided ``setupCallback`` and no longer applies it to form sections that are added, all existing

### Implementations

* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)