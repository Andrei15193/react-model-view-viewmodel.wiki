###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IValidationConfig\<TValidatableViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig) / watchedProperties property

A collection of property names to watch for. The validation is carried out only if the specified properties have changed. These come in addition to the filters that is placed on the target. The target is not validated when its [error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error), [isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid) and [isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid) properties change.

This is an optional read-only property.  
Property type: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/string)\>

```typescript
readonly watchedProperties?: readonly string[]
```