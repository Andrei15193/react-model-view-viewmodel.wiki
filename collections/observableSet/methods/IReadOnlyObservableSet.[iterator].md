###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet) / [iterator] method

Gets an iterator that provides each element in the set.

```ts
[iterator](): IterableIterator<TItem, any, any>
```

Source reference: [`src/collections/observableSet/IReadOnlyObservableSet.ts:21`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableSet/IReadOnlyObservableSet.ts#L21).

### Returns: [IterableIterator](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)\<_TItem_, [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any), [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)\>

An iterator going over each element in the set.

### See also

* [Set[@@iterator]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Set/@@iterator)