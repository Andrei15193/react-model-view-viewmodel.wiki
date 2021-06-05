###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / EventHandler\<TEventArgs\> type

Represents an event handler callback.

```typescript
type EventHandler<TEventArgs> = (subject: object, args: TEventArgs) => void
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context when notifying subscribers.

### Parameters
* **subject**: [object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object), the object that raised the event.
* **args**: _TEventArgs_, a set of arguments that provide context for the event.