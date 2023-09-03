###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useObservableCollection\<TItem\> hook

Watches an obserable collection for changes, requesting a render when it does. The collection is the only hook dependency.

```typescript
function useObservableCollection<TItem>(observableCollection: IReadOnlyObservableCollection<TItem>): void
```

### Template Parameters
* **TItem**: rhe type of items the collection contains.

### Parameters
* **observableCollection**: [IReadOnlyObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)\<_TItem_\>, the collection to watch.