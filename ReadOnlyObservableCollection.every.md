###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / every method

Checks whether all elements in the collection fulfil a given condition.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public every(predicate: (item: TItem, index: number, array: IReadOnlyObservableCollection<TItem>) => boolean): boolean
```

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the check for each item.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.

### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Returns `true` if the provided `predicate` is `true` for all items; otherwise `false`.

### See
* [Array.every](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/every)

----

Checks whether all elements in the collection fulfil a given condition.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public every<TContext>(predicate: (this: TContext, item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => boolean, thisArg: TContext): boolean
```

### Template Parameters
* **TContext**: the context type in which the callback is executed.

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the check for each item.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.
* **thisArg**: _TContext_, a value to use as context when checking items.

### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Returns `true` if the provided `predicate` is `true` for all items; otherwise `false`.

### See
* [Array.every](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
