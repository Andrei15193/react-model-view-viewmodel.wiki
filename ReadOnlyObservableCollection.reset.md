###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / reset method

Resets the contents of the collection by clearing it and setting the provided items. Returns the new length of the collection. Similar to calling `collection.splice(0, collection.length, ...items)`.

This is a [protected](https://www.typescriptlang.org/docs/handbook/2/classes.html#protected) method.

```typescript
protected reset(...items: readonly TItem[]): number
```

### Parameters
* **items**: ``readonly`` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), the new content of the collection.

### Returns: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
Returns the new length of the collection.

### See
* [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
