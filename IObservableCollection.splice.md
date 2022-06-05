###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / splice method

Removes and/or adds elements to the collection and returns the deleted elements.

```typescript
splice(start: number, deleteCount?: number, ...items: readonly TItem[]): TItem[]
```

### Parameters
* **start**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the zero-based location in the collection from which to start removing elements.
* **deleteCount**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the number of elements to remove.
* **items**: `readonly` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), optional, the items to insert at the given start location.

### Returns: [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
An array containing the elements that were deleted.

### See
* [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)