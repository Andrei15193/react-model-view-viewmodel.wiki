###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IConfigurableFormCollection\<TSection, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection) / withItemSetup method

Configures the provided ``setupCallback`` and applies it on all existing form sections within the collection
and to any form section that is added.

```ts
withItemSetup(
  setupCallback: FormSetupCallback<TSection, TValidationError>
): this
```

Source reference: [`src/forms/IConfigurableFormCollection.ts:24`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/IConfigurableFormCollection.ts#L24).

### Parameters

* **setupCallback**: [FormSetupCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormSetupCallback)\<_TSection_, _TValidationError_\>  
The callback performing the setup.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)