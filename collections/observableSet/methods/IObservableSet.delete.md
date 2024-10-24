###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet) / delete method

Ensures the provided ``item`` is not in the set.

```ts
delete(
  item: TItem
): boolean
```

Source reference: [`src/collections/observableSet/IObservableSet.ts:22`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IObservableSet.ts#L22).

### Parameters

* **item**: _TItem_  
The item to remove from the set.

### Returns: [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

Returns ``true`` if the provided item was found and removed from the set; otherwise ``false``.

### See also

* [Set.delete](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/delete)