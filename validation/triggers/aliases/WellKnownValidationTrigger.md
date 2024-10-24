###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / WellKnownValidationTrigger\<TKey, TItem\> alias

Represent a set of well-known validation triggers. These are used to simplify
object validator configurations as a view model or observable collection can
be directly passed as a trigger.

```ts
type WellKnownValidationTrigger<TKey = unknown, TItem = unknown>
= INotifyPropertiesChanged
| INotifyCollectionChanged<unknown>
| INotifyCollectionReordered<unknown>
| INotifySetChanged<unknown>
| INotifyMapChanged<unknown, unknown>
| [
    INotifyMapChanged<TKey, TItem> | Iterable<[TKey, TItem]>,
    ValidationTriggerSelector<TItem>
  ]
| [
    INotifyCollectionChanged<TItem> | INotifySetChanged<TItem> | Iterable<TItem>,
    ValidationTriggerSelector<TItem>
  ];
```

Source reference: [`src/validation/triggers/ValidationTrigger.ts:20`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/validation/triggers/ValidationTrigger.ts#L20).

### Generic Parameters

* **TKey** - The type of keys the map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

* **TItem** - The type of items the collection, set, or map contains.

  Default value: [`unknown`](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown).

### See also

* [Form.validation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form.validation)
* [IObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator)
* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)