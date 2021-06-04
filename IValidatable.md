###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IValidatable interface

Represents an interface for objects that can be validated.

Extends [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable).

```typescript
export interface IValidatable extends IReadOnlyValidatable
```

### Properties
* **[isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid)**: a flag indicating whether the field is valid. Generally, when there is no associated error message.
* **[isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid)**: a flag indicating whether the field is invalid. Generally, when there is an associated error message.
* **[error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.error)**: an error message (or translation key) providing information as to why the field is invalid.