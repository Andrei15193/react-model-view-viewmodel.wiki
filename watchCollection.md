###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / watchCollection\<TItem\> hook

Watches the collection for changes, requesting a render when it does. The collection is the only hook dependency.

```typescript
function watchCollection<TItem>(observableCollection: IReadOnlyObservableCollection<TItem>): void
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Parameters
* **observableCollection**: [IReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TItem_\>, the collection to watch.