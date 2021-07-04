###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) / shift method

Removes the first element from the collection and returns it. If the collection is empty, undefined is returned.

```typescript
shift(): TItem | undefined
```

### Returns: _TItem_
Returns the removed element from the start of the collection or [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) if the collection is empty.

### See
* [Array.shift](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)