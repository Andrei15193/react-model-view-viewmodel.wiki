###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator) / triggers property

Gets the validation triggers that have been configured.

Property type: [IReadOnlyObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet)\<[WellKnownValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger) | [ValidationTrigger](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)\<[`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown)\>\>.

```ts
readonly triggers: IReadOnlyObservableSet<WellKnownValidationTrigger | ValidationTrigger<unknown>>
```

Source reference: [`src/validation/objectValidator/IReadOnlyObjectValidator.ts:25`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/objectValidator/IReadOnlyObjectValidator.ts#L25).