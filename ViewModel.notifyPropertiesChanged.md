###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel) / notifyPropertiesChanged method

Notifies all [propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.propertiesChanged) subscribers that the provided property names may have changed.

This is a [protected](https://www.typescriptlang.org/docs/handbook/2/classes.html#protected) method.

```typescript
protected notifyPropertiesChanged(changedProperty: string, ...otherChangedProperties: readonly string[]): void
```

### Parameters
* **changedProperty**: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String), the name of the property that may have changed.
* **otherChangedProperties**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)\>, the name of other properties that may have changed.