###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / reset method

Resets the contents of the collection by clearing it and setting the provided items. Returns the new length of the collection.

```typescript
reset(...items: readonly TItem[]): number
```

### Parameters
* **items**: ``readonly`` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), the new content of the collection.

### Returns: [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
Returns the new length of the collection.