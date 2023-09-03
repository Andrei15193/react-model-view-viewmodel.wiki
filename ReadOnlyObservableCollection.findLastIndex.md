###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / findLastIndex method

Returns the index of the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `-1` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLastIndex(predicate: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => boolean): number
```

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the item check.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.

### Returns: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
Returns the index of the last item for which the provided `predicate` evaluates to `true`; otherwise `-1`.

### See
* [Array.findLastIndex](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLastIndex)

----

Returns the index of the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `-1` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLastIndex<TContext>(predicate: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => boolean, thisArg: TContext): number
```

### Template Parameters
* **TContext**: the context type in which the callback is executed.

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the item check.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.
* **thisArg**: _TContext_, a value to use as context when checking items.

### Returns: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
Returns the index of the last item for which the provided `predicate` evaluates to `true`; otherwise `-1`.

### See
* [Array.findLastIndex](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLastIndex)
