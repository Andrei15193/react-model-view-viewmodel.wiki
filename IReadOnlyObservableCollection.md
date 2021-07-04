###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IReadOnlyObservableCollection\<TItem\> interface

Represents a read-only observable collection based on the read-only array interface.

Extends ``readonly`` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged) and [INotifyCollectionChanged\<_TItem_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged).

```typescript
interface IReadOnlyObservableCollection<TItem> extends Readonly<TItem[]>, INotifyPropertiesChanged, INotifyCollectionChanged<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Methods
* **[toArray](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection.toArray)**: converts the observable collection to a native JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).