###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DispatchEvent\<TEventArgs\> class

----

### DEPRECATED!

In future versions this class will be removed, switch to [EventDispatcher](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher), this is only a rename.

----

A base implementation of an event. To avoid misuse, declare a [private](https://www.typescriptlang.org/docs/handbook/2/classes.html#private) event of this type and expose it as an [IEvent\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent).

Implements [IEvent\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent).

```typescript
class DispatchEvent<TEventArgs = void> implements IEvent<TEventArgs>
```

### Template Parameters
* **TEventArgs**: optional, can be used to provide context when notifying subscribers.

### Methods
* **[subscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DispatchEvent.subscribe)**: subscribes the given ``eventHandler`` to the event.
* **[unsubscribe](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DispatchEvent.unsubscribe)**: unsubscribes the given ``eventHandler`` to the event. The exact same object that was used to subscribe to the event must be passed as well.
* **[dispatch](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DispatchEvent.dispatch)**: dispatches a notification to all subscribers.

### Example

This is a basic implementation of [IEvent\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) allowing instances to be wrapped as private fields and exposed as [IEvent\<_TEventArgs_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) objects in order to allow users to only subscribe and unsubscribe from the event while only the object exposing the event can raise (dispatch) the event.

```typescript
class MyObject {
    private readonly _myEvent: DispatchEvent = new DispatchEvent();

    public get myEvent(): IEvent {
        return this._myEvent;
    }

    public doSomething(): void {
        // some code
        this._meEvent.dispatch(this);
    }
}

const myObject = new MyObject();
myObject.myEvent.subscribe({
    handle(suject) {
        // handle event
    }
});

// myObject.myEvent.dispatch - does not work, IEvent does not expose a dispatch method.
myObject.doSomething();
```