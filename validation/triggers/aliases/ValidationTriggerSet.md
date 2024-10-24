###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ValidationTriggerSet alias

Represents a single validation trigger or a range of validation triggers that should be
configured for an individual target.

```ts
type ValidationTriggerSet
= WellKnownValidationTrigger
| ValidationTrigger
| readonly (WellKnownValidationTrigger | ValidationTrigger)[];
```

Source reference: [`src/validation/triggers/ValidationTriggerSelector.ts:22`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ValidationTriggerSelector.ts#L22).

### See also

* [`Form.validation`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.validation)
* [`IObjectValidator<TValidatable, TValidationError>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator)
* [`WellKnownValidationTrigger<TKey, TItem>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger)