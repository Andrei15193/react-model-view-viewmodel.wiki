###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet) / keys method

Gets an iterator that provides each element in the collection, this is an alias for [`ReadOnlyObservableSet.values`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet.values)

```ts
public keys(): IterableIterator<TItem, any, any>
```

Source reference: [`src/collections/observableSet/ReadOnlyObservableSet.ts:67`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/ReadOnlyObservableSet.ts#L67).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over each key in the collection.

### See also

* [Set.keys](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/keys)