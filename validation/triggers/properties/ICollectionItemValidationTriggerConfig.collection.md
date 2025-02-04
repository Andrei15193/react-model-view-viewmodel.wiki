###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ICollectionItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig) / collection property

Gets the collection containing the items that may trigger validation.

Property type: [INotifyCollectionChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)\<_TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<_TItem_\>.

```ts
readonly collection: INotifyCollectionChanged<TItem> | Iterable<TItem>
```

Source reference: [`src/validation/triggers/CollectionItemValidationTrigger.ts:21`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/validation/triggers/CollectionItemValidationTrigger.ts#L21).