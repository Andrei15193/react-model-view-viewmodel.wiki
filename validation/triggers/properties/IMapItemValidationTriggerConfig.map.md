###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IMapItemValidationTriggerConfig\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig) / map property

Gets the map containing the items that may trigger validation.

Property type: [INotifyMapChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)\<_TKey_, _TItem_\> & [Iterable](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)\<\[_TKey_, _TItem_\]\>.

```ts
readonly map: INotifyMapChanged<TKey, TItem> | Iterable<[TKey, TItem]>
```

Source reference: [`src/validation/triggers/MapItemValidationTrigger.ts:22`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/validation/triggers/MapItemValidationTrigger.ts#L22).