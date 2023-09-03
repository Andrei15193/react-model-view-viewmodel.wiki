###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [EventDispatcher\<TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher) / dispatch method

Dispatches a notification to all subscribers.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) method.

```typescript
public unsubscribe(eventHandler: IEventHandler<TEventArgs>): void
```

### Parameters
* **subject**: [object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object), the object raising the event, generally the object which is exposing it.
* **args**: _TEventArgs_, a set of arguments that provide context for the event.