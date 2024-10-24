###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useObservableSet hook

Watches an observable set for changes. The set is the only hook dependency.

```ts
function useObservableSet<TObservableSet extends undefined | null | INotifySetChanged<TItem>, TItem>(
  observableSet: TObservableSet
): TObservableSet
```

Source reference: [`src/hooks/UseObservableSet.ts:11`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseObservableSet.ts#L11).

### Generic Parameters

* **TObservableSet** - The observable set type.

  Type constraints: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [INotifySetChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)\<_TItem_\>.

* **TItem** - The type of items the set contains.

### Parameters

* **observableSet**: _TObservableSet_  
The set to watch.

### Returns: _TObservableSet_

Returns the provided observable set.