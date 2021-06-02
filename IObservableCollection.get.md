###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / get method

Gets the item at the provided ``index``.

```typescript
get(index: number): TItem
```

### Parameters
* **index**: [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index from which to retrieve an item.

### Returns: _TItem_
Returns the item at the provided ``index``.

### Throws: [RangeError](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/RangeError)
Thrown when the index is outside the bounds of the collection.