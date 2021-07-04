###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ItemRemovedCallback\<TItem\> type

Represents an item removal callback.

```typescript
type ItemRemovedCallback<TItem> = (item: TItem, index: number) => void
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Parameters
* **item**: _TItem_, the item that was removed from the collection.
* **index**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the index from which the item was removed.