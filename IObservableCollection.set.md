###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / set method

Sets the provided ``item`` at the provided ``index``.

```typescript
set(index: number, item: TItem): void
```

### Parameters
* **index**: [number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index to which to set the item.
* **item**: _TItem_, the item to set.

### Throws: [RangeError](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/RangeError)
Thrown when the index is outside the bounds of the collection.