###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / entries method

Gets an iterator that provides index-item pairs for each element in the collection.

```ts
public entries(): IterableIterator<[number, TItem]>
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:131`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L131).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<\[[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), _TItem_\]\>

An iterator going over index-item pairs for each element in the collection.

### See also

* [Array.entries](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)