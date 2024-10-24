###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection) / join method

Aggregates the contained items into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) placing the provided ``separator`` between them.

```ts
public join(
  separator?: null | string
): string
```

Source reference: [`src/collections/observableCollections/ReadOnlyObservableCollection.ts:218`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ReadOnlyObservableCollection.ts#L218).

### Parameters

* **separator**: [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)  
The separator used to insert between items when aggregating them into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Returns: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)

The aggregated items as a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### See also

* [Array.join](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/join)