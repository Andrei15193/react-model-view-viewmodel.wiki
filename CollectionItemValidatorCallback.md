###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / CollectionItemValidatorCallback\<TValidatable, TItem\> type

Represents a collection bound validator callback.

```typescript
type CollectionItemValidatorCallback<TValidatable extends IReadOnlyValidatable, TItem> = (validatable: TValidatable, item: TItem, collection: readonly TItem[]) => string | undefined
```

### Template Parameters
* **TValidatable**: the type of validatable objects to validate. Must implement [IReadOnlyValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable).
* **TItem**: the type of items the collection contains.

### Parameters
* **validatable**: _TValidatable_, the object being validated.
* **item**: _TItem_, the item from which the validatable has been selected.
* **collection**: ``readonly`` [Array](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array)\<_TItem_\>, the collection to which the item belongs.

### Returns: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) or [undefined](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined)
Returns an error message (or translation key) providing information as to why the validatable is invalid.