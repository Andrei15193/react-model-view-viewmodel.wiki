###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / add method

Ensures the provided ``item`` is in the set. There can be at most only one instance of an item in a set at any given time.

```ts
protected add(
  item: TItem
): this
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:260`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L260).

### Parameters

* **item**: _TItem_  
The item to add to the set.

### Returns: [`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)

The observable set on which the operation is performed.

### See also

* [Set.add](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/add)