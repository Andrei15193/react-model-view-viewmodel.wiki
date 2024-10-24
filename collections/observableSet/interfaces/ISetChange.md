###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ISetChange\<TItem\> interface

Contains information about items that are added or removed from a set.

```ts
interface ISetChange<TItem>
```

Source reference: [`src/collections/observableSet/ISetChange.ts:5`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ISetChange.ts#L5).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `readonly` **[addedItems](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange.addedItems)** - The items that were added to the set.
* `readonly` **[operation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange.operation)** - The operation that was performed
* `readonly` **[removedItems](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange.removedItems)** - The items that were removed from the set.