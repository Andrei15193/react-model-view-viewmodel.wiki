###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / subscribe method

Removes elements from the collection and returns the deleted elements.

```typescript
splice(start: number, deleteCount?: number): TItem[]
```

### Parameters
* **start**: [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the zero-based location in the collection from which to start removing elements.
* **deleteCount**: [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the number of elements to remove.

### Returns: [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
An array containing the elements that were deleted.