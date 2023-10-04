###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidatorCallback\<TValidatable\> type

Represents a validator callback.

```typescript
type ValidatorCallback<TValidatable extends IReadOnlyValidatable> = (validatable: TValidatable) => string | undefined
```

### Template Parameters
* **TValidatable**: the type of validatable objects to validate. Must implement [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable).

### Parameters
* **validatable**: _TValidatable_, the object being validated.

### Returns: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) or [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)
Returns an error message (or translation key) providing information as to why the validatable is invalid.