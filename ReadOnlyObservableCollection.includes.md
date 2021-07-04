###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / includes method

Checks whether the provided item is contained by the collection.

```typescript
includes(searchElement: TItem, fromIndex?: number): boolean
```

### Parameters
* **searchElement**: _TItem_, the item to search for.
* **fromIndex**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the index from where to start the search.

### Returns: [Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Returns `true` if the provided item is found in the collection; otherwise `false`.

### See
* [Array.includes](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
