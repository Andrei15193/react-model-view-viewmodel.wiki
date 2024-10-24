###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / INotifySetChanged\<TItem\> interface

Notifies when a set has items added or removed to it.

```ts
interface INotifySetChanged<TItem>
```

Source reference: [`src/collections/observableSet/INotifySetChanged.ts:7`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/INotifySetChanged.ts#L7).

### Generic Parameters

* **TItem** - The type of items the set contains.

### Properties

* `readonly` **[setChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged.setChanged)** - An event that is raised when the set changed by adding or removing items.

### Implementations

* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
* [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)