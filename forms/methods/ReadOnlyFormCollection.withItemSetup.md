###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection) / withItemSetup method

Configures the provided ``setupCallback`` and applies it on all existing form sections within the collection
and to any form section that is added.

```ts
public withItemSetup(
  setupCallback: FormSetupCallback<TForm, TValidationError>
): this
```

Source reference: [`src/forms/ReadOnlyFormCollection.ts:110`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/ReadOnlyFormCollection.ts#L110).

### Parameters

* **setupCallback**: [FormSetupCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormSetupCallback)\<_TForm_, _TValidationError_\>  
The callback performing the setup.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)