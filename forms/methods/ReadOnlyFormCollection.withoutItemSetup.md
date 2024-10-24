###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection) / withoutItemSetup method

Removes the provided ``setupCallback`` and no longer applies it to form sections that are added, all existing
form sections are reset and re-configured using the remaining setup callbacks.

```ts
public withoutItemSetup(
  setupCallback: FormSetupCallback<TForm, TValidationError>
): this
```

Source reference: [`src/forms/ReadOnlyFormCollection.ts:126`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/ReadOnlyFormCollection.ts#L126).

### Parameters

* **setupCallback**: [FormSetupCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormSetupCallback)\<_TForm_, _TValidationError_\>  
The callback performing the setup.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)