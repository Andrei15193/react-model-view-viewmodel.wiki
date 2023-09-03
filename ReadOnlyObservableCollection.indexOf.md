###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / indexOf method

Returns the first index of an item, or `-1` if none can be found.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public indexOf(searchElement: TItem, fromIndex?: number): number
```

### Parameters
* **searchElement**: _TItem_, the item to search for.
* **fromIndex**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the index from where to start the search.

### Returns: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)
Returns the index where the provided `searchElement` was first found; otherwise `-1`.

### See
* [Array.indexOf](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
