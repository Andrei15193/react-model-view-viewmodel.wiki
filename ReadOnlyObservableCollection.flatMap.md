###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / flatMap method

Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) by mapping all items in the collection and the flattening the result by one level.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public flatMap<TResult>(callback: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => TResult | readonly TResult[]): TResult[]
```

### Template Parameters
* **TResult**: the type to map each item to.

### Parameters
* **callback**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback mapping each item.
  #### Parameters:
  * **item**: _TItem_, the item being mapped.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being mapped.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: _TResult_ or `readonly` [_TResult\[\]_](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
  Returns the mapped item(s).

### Returns: [_TResult_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
Returns a mapped and one level flattened [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

### See
* [Array.flatMap](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)

----

Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) by mapping all items in the collection and the flattening the result by one level.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public flatMap<TResult, TContext>(callback: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => TResult | readonly TResult[], thisArg: TContext): TResult[]
```

### Template Parameters
* **TResult**: the type to map each item to.
* **TContext**: the context type in which the callback is executed.

### Parameters
* **callback**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback mapping each item.
  #### Parameters:
  * **item**: _TItem_, the item being mapped.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being mapped.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: _TResult_ or `readonly` [_TResult\[\]_](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
  Returns the mapped item(s).
* **thisArg**: _TContext_, a value to use as context when evaluating items.

### Returns: [_TResult_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
Returns a mapped and one level flattened [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

### See
* [Array.flatMap](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)
