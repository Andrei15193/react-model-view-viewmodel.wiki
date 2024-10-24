###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet) / delete method

This method overrides [ReadOnlyObservableSet.delete](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.delete).

Ensures the provided ``item`` is not in the set.

```ts
public delete(
  item: TItem
): boolean
```

Source reference: [`src/collections/observableSet/ObservableSet.ts:33`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ObservableSet.ts#L33).

### Parameters

* **item**: _TItem_  
The item to remove from the set.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided item was found and removed from the set; otherwise ``false``.

### See also

* [Set.add](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/add)