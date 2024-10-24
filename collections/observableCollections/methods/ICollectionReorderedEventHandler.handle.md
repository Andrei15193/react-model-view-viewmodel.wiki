###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [ICollectionReorderedEventHandler\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedEventHandler) / handle method

The method that handles the event.

```ts
handle(
  subject: TSubject,
  movedItems: ICollectionReorder<TItem>
): void
```

Source reference: [`src/collections/observableCollections/ICollectionReorderedEventHandler.ts:10`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/collections/observableCollections/ICollectionReorderedEventHandler.ts#L10).

### Parameters

* **subject**: _TSubject_  
The object that raised the event.

* **movedItems**: [ICollectionReorder](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder)\<_TItem_\>