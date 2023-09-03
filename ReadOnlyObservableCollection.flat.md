###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / flat method

Returns a new JavaScript [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) containing the flattened sub-arrays by recursively concatenating them.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public flat<TDepth extends number = 1>(depth?: TDepth): FlatArray<readonly TItem[], TDepth>[]
```

### Template Parameters
* **TDepth**: the number of levels to flatten.  
Must extend [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), default: `1`.

### Parameters
* **depth**: [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number), optional, the number of levels to flatten.

### Returns: [_TItem_\[\]](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)
Returns a flattened [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array).

### See
* [Array.flat](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
