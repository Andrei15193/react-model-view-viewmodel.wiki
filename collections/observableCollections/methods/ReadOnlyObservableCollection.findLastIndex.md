###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / findLastIndex method

Returns the index of the last item that satisfies the given condition.

```ts
public findLastIndex<TContext = void>(
  predicate: (this: TContext, item: TItem, index: number, collection: this) => boolean,
  thisArg?: TContext
): number
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:597`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L597).

### Generic Parameters

* **TContext** - The context type in which the callback is executed.

  Default value: [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void).

### Parameters

* **predicate**: (this:_TContext_, item:_TItem_, index:[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), collection:[`this`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/this)) => [`boolean`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)  
The callback performing the item check.

* **thisArg**: _TContext_  
A value to use as context when evaluating items.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

Returns the index of the last item for which the provided ``predicate`` evaluates to ``true``; otherwise ``-1``.

### See also

* [Array.findLastIndex](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLastIndex)