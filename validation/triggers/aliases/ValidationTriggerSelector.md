###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidationTriggerSelector\<T\> alias

Represents a callback selector for individual items when configuring collection-based triggers.

```ts
type ValidationTriggerSelector<T>
  = (object: T) => ValidationTriggerSet;
```

Source reference: [`src/validation/triggers/ValidationTriggerSelector.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ValidationTriggerSelector.ts#L12).

### Generic Parameters

* **T**

### See also

* [`WellKnownValidationTrigger<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger)