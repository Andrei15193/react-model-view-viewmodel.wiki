###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / forEach method

Iterates over the entire collections executing the ``callback`` for each.

```ts
public forEach<TContext>(
  callback: (this: TContext, item: TItem, key: TItem, set: this) => void,
  thisArg?: TContext
): void
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:235`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L235).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

### Parameters

* **callback**: (this:_TContext_, item:_TItem_, key:_TItem_, set:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void)  
The callback processing each item.

* **thisArg**: _TContext_  
A value to use as context when processing items.

### See also

* [Set.forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/forEach)