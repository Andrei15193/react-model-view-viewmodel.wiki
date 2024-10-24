###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ISetItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig) / set property

Gets the set containing the items that may trigger validation.

Property type: [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>.

```ts
readonly set: INotifySetChanged<TItem> | Iterable<TItem, any, any>
```

Source reference: [`src/validation/triggers/SetItemValidationTrigger.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/SetItemValidationTrigger.ts#L20).