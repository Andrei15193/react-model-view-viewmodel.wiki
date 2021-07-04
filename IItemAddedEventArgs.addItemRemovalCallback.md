###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IItemAddedEventArgs\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IItemAddedEventArgs) / addItemRemovalCallback method

Subscribes the provided `callback` that will be executed when the item is removed.

```typescript
addItemRemovalCallback(callback: ItemRemovedCallback<TItem>): void
```

### Parameters
* **callback**: [ItemRemovedCallback<_TItem_>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ItemRemovedCallback), A callback that will be invoked when the item is removed.