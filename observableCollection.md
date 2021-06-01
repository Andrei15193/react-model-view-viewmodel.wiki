###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / observableCollection function

Creates an observable collection containing the provided items.

```typescript
function observableCollection<TItem>(...items: readonly TItem[]): IObservableCollection<TItem>
```

### Parameters
* **items**: ``readonly`` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), the items to initialize the collection with.

### Returns: [IObservableCollection\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection)
Returns the initialized observable collection.