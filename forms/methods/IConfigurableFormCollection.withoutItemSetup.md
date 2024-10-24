###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IConfigurableFormCollection\<TSection, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection) / withoutItemSetup method

Removes the provided ``setupCallback`` and no longer applies it to form sections that are added, all existing
form sections are reset and re-configured using the remaining setup callbacks.

```ts
withoutItemSetup(
  setupCallback: FormSetupCallback<TSection, TValidationError>
): this
```

Source reference: [`src/forms/IConfigurableFormCollection.ts:31`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/IConfigurableFormCollection.ts#L31).

### Parameters

* **setupCallback**: [FormSetupCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormSetupCallback)\<_TSection_, _TValidationError_\>  
The callback performing the setup.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)