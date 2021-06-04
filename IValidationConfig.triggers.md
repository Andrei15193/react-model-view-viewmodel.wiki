###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IValidationConfig\<TValidatableViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig) / triggers property

Additional validation triggers, if the target or any of the triggers notify of properties changing then a validation is done on the target.

This is an optional read-only property.  
Property type: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged)\>

```typescript
readonly triggers?: readonly INotifyPropertiesChanged[]
```