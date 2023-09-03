###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / findLast method

Returns the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLast(predicate: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => boolean): TItem | undefined
```

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the item check.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.

### Returns: _TItem_
Returns the last item for which the provided `predicate` evaluates to `true`; otherwise `undefined`.

### See
* [Array.findLast](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLast)

----

Returns the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLast<TContext>(predicate: (this: TContext, item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => boolean, thisArg: TContext): TItem | undefined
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

### Returns: _TItem_
Returns the last item for which the provided `predicate` evaluates to `true`; otherwise `undefined`.

### See
* [Array.findLast](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLast)

----

Returns the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLast<TResult extends TItem>(predicate: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => item is TResult): TResult | undefined
```

### Template Parameters
* **TResult**: the type of item to find.  
  Must extend _TItem_.

### Parameters
* **predicate**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback performing the item check.
  #### Parameters:
  * **item**: _TItem_, the item being evaluated.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being evaluated.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
  #### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
  Returns `true` if the provided item satisfies the condition; `false` otherwise.

### Returns: _TResult_
Returns the last item for which the provided `predicate` evaluates to `true`; otherwise `undefined`.

### See
* [Array.findLast](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLast)

----

Returns the last item for which the provided `predicate` evaluated to `true`, if no item can be found then `undefined` is returned.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public findLast<TResult extends TItem, TContext>(predicate: (this: TContext, item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => item is TResult, thisArg: TContext): TResult | undefined
```

### Template Parameters
* **TResult**: the type of item to find.  
  Must extend _TItem_.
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

### Returns: _TResult_
Returns the last item for which the provided `predicate` evaluates to `true`; otherwise `undefined`.

### See
* [Array.findLast](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/findLast)
