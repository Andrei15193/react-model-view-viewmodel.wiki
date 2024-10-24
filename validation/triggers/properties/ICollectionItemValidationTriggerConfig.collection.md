###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ICollectionItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig) / collection property

Gets the collection containing the items that may trigger validation.

Property type: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>.

```ts
readonly collection: INotifyCollectionChanged<TItem> | Iterable<TItem, any, any>
```

Source reference: [`src/validation/triggers/CollectionItemValidationTrigger.ts:21`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/CollectionItemValidationTrigger.ts#L21).