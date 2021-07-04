###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / get method

Gets the item at the provided ``index``.

This is a [protected](https://www.typescriptlang.org/docs/handbook/2/classes.html#protected) method.

```typescript
protected get(index: number): TItem
```

### Parameters
* **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index from which to retrieve an item.

### Returns: _TItem_
Returns the item at the provided ``index``.

### Throws: [RangeError](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/RangeError)
Thrown when the index is outside the bounds of the collection.
