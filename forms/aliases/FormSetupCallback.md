###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / FormSetupCallback\<TSection, TValidationError\> alias

Represents a callback used to configure an individual form section within a collection.

```ts
type FormSetupCallback<TSection extends Form<TValidationError>, TValidationError = string>
  = (section: TSection) => void;
```

Source reference: [`src/forms/IConfigurableFormCollection.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/forms/IConfigurableFormCollection.ts#L9).

### Generic Parameters

* **TSection** - The form section type to configure.

  Type constraints: [Form](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)\<_TValidationError_\>.

* **TValidationError** - The concrete type for representing validation errors (strings, enums, numbers etc.).

  Default value: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).