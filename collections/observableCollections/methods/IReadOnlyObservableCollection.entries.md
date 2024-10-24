###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / entries method

Gets an iterator that provides index-item pairs for each element in the collection.

```ts
entries(): IterableIterator<[number, TItem], any, any>
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:37`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L37).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<\[[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), _TItem_\], [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over index-item pairs for each element in the collection.

### See also

* [Array.entries](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)