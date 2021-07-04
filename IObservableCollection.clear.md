###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / clear method

Clears the contents of the collection and returns the removed items, similar to calling ``splice(0, collection.length)``.

```typescript
clear(): TItem[]
```

### Returns: [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
An array containing the elements that were deleted.

### See
* [Array.splice](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)