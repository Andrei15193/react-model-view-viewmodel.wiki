###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection) / join method

Aggregates the contained items into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) placing the provided ``separator`` between them.

```ts
join(
  separator?: null | string
): string
```

Source reference: [`src/collections/observableCollections/IReadOnlyObservableCollection.ts:221`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/IReadOnlyObservableCollection.ts#L221).

### Parameters

* **separator**: [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)  
The separator used to insert between items when aggregating them into a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### Returns: [`string`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)

The aggregated items as a [`String`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String).

### See also

* [Array.join](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/join)