###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / forEach method

Executes the given callback for each item in the collection.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public forEach(callbackfn: (item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => void): void
```

### Parameters
* **callbackfn**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback processing each item.
  #### Parameters:
  * **item**: _TItem_, the item being processed.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being processed.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.

### See
* [Array.forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

----

Executes the given callback for each item in the collection.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public forEach<TContext>(callbackfn: (this: TContext, item: TItem, index: number, collection: IReadOnlyObservableCollection<TItem>) => void, thisArg: TContext): void
```

### Template Parameters
* **TContext**: the context type in which the callback is executed.

### Parameters
* **callbackfn**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), the callback processing each item.
  #### Parameters:
  * **item**: _TItem_, the item being processed.
  * **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index of the item being processed.
  * **collection**: [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection), the collection being iterated.
* **thisArg**: _TContext_, a value to use as context when processing items.

### See
* [Array.forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
