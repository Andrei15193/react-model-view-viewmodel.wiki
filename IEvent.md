Represents an event to which objects can subscribe and unsubscribe from. Similar to an event in .NET.

```typescript
interface IEvent<TEventArgs = void>
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context when notifying subscribers.

### Methods
* subscribe
* unsubscribe