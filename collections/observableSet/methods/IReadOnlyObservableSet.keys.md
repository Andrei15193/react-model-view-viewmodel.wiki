###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet) / keys method

Gets an iterator that provides each element in the set, this is an alias for [`IReadOnlyObservableSet.values`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet.values)

```ts
keys(): IterableIterator<TItem, any, any>
```

Source reference: [`src/collections/observableSet/IReadOnlyObservableSet.ts:35`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IReadOnlyObservableSet.ts#L35).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over each item in the set.

### See also

* [Set.keys](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/keys)