###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / toSpliced method

Returns a JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the spliced items of the collection.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public toSpliced(start: number, deleteCount?: number, ...items: readonly TItem[]): TItem[]
```

### Parameters
* **start**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), the zero-based location in the collection from which to start removing elements.
* **deleteCount**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the number of elements to remove.
* **items**: `readonly` [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array), optional, the items to insert at the given start location.

### Returns: [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
A new [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) without the removed items and containing the replacements.

### See
* [ObservableCollection\<TItem\>.splice](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection.splice)
* [Array.toSpliced](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/toSpliced)
