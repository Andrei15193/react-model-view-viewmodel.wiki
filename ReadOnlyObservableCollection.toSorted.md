###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / toSorted method

Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the items of the collection in ascending order.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public toSorted(compareFn?: (a: TItem, b: TItem) => number): TItem[]
```

### Parameters
* **compareFn**: [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function), optional, a callback used to determine the sort order between two items.
  #### Parameters:
  * **a**: _TItem_, the first item for comparison.
  * **b**: _TItem_, the second item for comparison.
  #### Returns: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
  Returns the comparison result. Less than `0` (zero) means `a` is less than `b`, greater than `0` (zero) means `a` is greater than `b`, and `0` (zero) means the two items are equal.

### Returns: [_TResult_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) with the elements sorted in ascending order.

### See
* [Array.toSorted](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)