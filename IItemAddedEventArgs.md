###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IItemAddedEventArgs\<TItem\> interface

Contains information about the item that was added to a collection, including the option to subscribe a clean-up callback.

```typescript
interface IItemAddedEventArgs<TItem>
```

### Template Parameters
* **TItem**: the type of items the collection contains.

### Properties
* **[item](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IItemAddedEventArgs.item)**: the item that was added.
* **[index](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IItemAddedEventArgs.index)**: the index where the item was added.

### Methods
* **[addItemRemovalCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IItemAddedEventArgs.addItemRemovalCallback)**: subscribes the provided `callback` that will be executed when the item is removed.