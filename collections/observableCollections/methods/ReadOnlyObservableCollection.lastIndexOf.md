###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / lastIndexOf method

Returns the last index of an item, or ``-1`` if none can be found.

```ts
public lastIndexOf(
  searchElement: TItem,
  fromIndex?: number
): number
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:269`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L269).

### Parameters

* **searchElement**: _TItem_  
The item to search for.

* **fromIndex**: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)  
The index from where to start searching backwards.

### Returns: [`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)

Returns the index where the provided ``searchElement`` was last found; otherwise ``-1``.

### See also

* [Array.lastIndexOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/lastIndexOf)