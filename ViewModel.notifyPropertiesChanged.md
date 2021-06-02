###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel) / notifyPropertiesChanged method

Notifies all [propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged) subscribers that the provided property names may have changed.

This is a protected method.

```typescript
protected notifyPropertiesChanged(changedProperty: string, ...otherChangedProperties: readonly string[]): void
```

### Parameters
* **changedProperty**: [string](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String), the name of the property that may have changed.
* **otherChangedProperties**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[string](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)\>, the name of other properties that may have changed.