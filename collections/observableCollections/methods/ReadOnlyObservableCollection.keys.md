###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / keys method

Gets an iterator that provides the indexes for each element in the collection.

```ts
public keys(): IterableIterator<number, any, any>
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:142`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L142).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<[`number`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over each index in the collection.

### See also

* [Array.keys](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/keys)