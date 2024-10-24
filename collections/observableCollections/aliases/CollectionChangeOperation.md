###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / CollectionChangeOperation alias

Describes all the possible operations that can add or remove items from a collection.

```ts
type CollectionChangeOperation
= "push"
| "pop"
| "unshift"
| "shift"
| "splice"
| "expand"
| "contract"
| "set"
| "fill"
| "copyWithin";
```

Source reference: [`src/collections/observableCollections/ICollectionChange.ts:19`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionChange.ts#L19).