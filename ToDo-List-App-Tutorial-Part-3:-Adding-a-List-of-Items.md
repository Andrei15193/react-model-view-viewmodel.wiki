With [ToDo List App Tutorial Part 2: Setup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-2:-Setup) completed, it's time to start coding. In this part we will install the [react-model-view-viewmodel](https://www.npmjs.com/package/react-model-view-viewmodel) package and write our very first view model. As we go along I will explain concepts from the library to help familiarize with it.

```pwsh
npm install --save react-model-view-viewmodel
```

We will structure the project into two directories, one being `components` and the other being `view-models`. This will help separate between presentation and logic at the UI level.

```
src/
    components/
    view-models/
```

Next, we will define our view model by extending the base one made available by the library. We can always have our own base implementation, basically **anything implementing the [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged) interface is a view model**. The core attribute of a view model is that it notifies whenever one of its properties change, the entire UI is built around the observer pattern.

```ts
import { ViewModel } from "react-model-view-viewmodel";

export class ToDoListViewModel extends ViewModel {
}
```

Ok, that's it! Off to the next part. No, just kidding.

We want this view model to manage a list of todo items, it will be responsible with loading and showing items. Let's go ahead and do that, we will define an array that contains just `string` values which correspond to the item description, we will refine this later on. We will expose these items as `readonly`. In order to load items we will define a `load` method which will pump some values into our array.

```ts
import { ViewModel } from "react-model-view-viewmodel";

export class ToDoListViewModel extends ViewModel {
    private readonly _items: string[] = [];

    public get items(): readonly string[] {
        return this._items;
    }

    public load(): void {
        this._items.push("I want", "to break", "free");
    }
}
```

Nothing special up to this point. The only issue here is that we are not following the contract of a view model. Whenever a property changes, we need to notify anyone who may be watching for changes (for instance, a component). Here, we will use a `protected` method that we get by inheriting the [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel) class.

Update the method with a call to [notifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel.notifyPropertiesChanged) at the end.

```ts
import { ViewModel } from "react-model-view-viewmodel";

export class ToDoListViewModel extends ViewModel {
    private readonly _items: string[] = [];

    public get items(): readonly string[] {
        return this._items;
    }

    public load(): void {
        this._items.push("I want", "to break", "free");
        this.notifyPropertiesChanged("items");
    }
}
```

Next, we will define our component that uses this view model to both load items and display them. For simplicity, we will expose a Load Items button which will call the `load` on our view model. The list will just display the `string` values that we have available.

```tsx
import React, { useCallback, useRef } from "react";
import { ToDoListViewModel } from "../view-models/todo-list-view-model";

export function ToDoList(): JSX.Element {
    const { current: viewModel } = useRef(new ToDoListViewModel());

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    return (
        <>
            <button onClick={loadItems}>Load Items</button>
            {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
        </>
    )
}

interface IToDoListItemProps {
    readonly item: string;
}

function ToDoListItem({ item }: IToDoListItemProps): JSX.Element {
    return (
        <div>{item}</div>
    );
}
```

We still need to update our entry point to render `ToDoList` as the root component.

```tsx
import React from "react";
import ReactDOM from "react-dom";
import { ToDoList } from "./components/todo-list";
import "./style.css"

ReactDOM.render(<ToDoList />, document.getElementById("app"));
```

----

This is perfect, the only problem is that it does not work hehe. The problem is that our `ToDoList` component does not listen for updates from our view model. We can do this with an `useEffect` where we subscribe to the [propertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged.propertiesChanged) event when the component mounts and unsubscribe on the clean-up callback. We wouldn't want to risk any memory leaks. When the view model changes we request a re-render by setting the state of the component. It would like something like this.

```tsx
const [_, setState] = useState({});
useEffect(
    () => {
        const eventHandler: IEventHandler<readonly string[]> = {
            handle() {
                setState({});
            }
        };
        viewModel.propertiesChanged.subscribe(eventHandler);
        return () => viewModel.propertiesChanged.unsubscribe(eventHandler);
    },
    [viewModel.propertiesChanged]
);
```

Now this would look ugly in every component, and having to do this would mean the library provides only partial support for MVVM in actuality. Not to worry, we can skip this boilerplate code by using the [watchViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/watchViewModel) custom hook. In addition to requesting a re-render, it contains a small optimisation through which the re-render is requested if a property has indeed changed.

```tsx
import React, { useCallback, useRef } from "react";
import { watchViewModel } from "react-model-view-viewmodel";
import { ToDoListViewModel } from "../view-models/todo-list-view-model";

export function ToDoList(): JSX.Element {
    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchViewModel(viewModel);

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    return (
        <>
            <button onClick={loadItems}>Load Items</button>
            {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
        </>
    )
}

interface IToDoListItemProps {
    readonly item: string;
}

function ToDoListItem({ item }: IToDoListItemProps): JSX.Element {
    return (
        <div>{item}</div>
    );
}
```

The list will now be updated when we click the Load Items button, but we will see only 3 items being displayed regardless of how many times we click the button. When we had our own code to listen for view model changes this did not happen, with every click 3 more items were being displayed. This is a side-effect of the optimisation made inside [watchViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/watchViewModel). Initially it does not know about the `items` property thus on first change it starts to track it (previous value was `undefined` now it is the array of items), when we change it a second time it compares the previous value and the new value and sees that it is actually the same array and thus there is no need to re-render the component.

This is intentional, a way to work around this is to create a new array at each `load` method call.

```ts
private _items: string[] = [];

public load(): void {
    this._items = this._items.concat("I want", "to break", "free");
    this.notifyPropertiesChanged("items");
}
```

An alternative would be to use an [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection) since we are actually watching for collection changes rather than view model changes. The collection itself can be seen as a view model itself, however it is a particular case of an observable instance.

```ts
import type { IObservableCollection, IReadOnlyObservableCollection } from "react-model-view-viewmodel";
import { ObservableCollection, ViewModel } from "react-model-view-viewmodel";

export class ToDoListViewModel extends ViewModel {
    private readonly _items: IObservableCollection<string> = new ObservableCollection<string>();

    public get items(): IReadOnlyObservableCollection<string> {
        return this._items;
    }

    public load(): void {
        this._items.push("I want", "to break", "free");
    }
}
```

We no longer need to notify that our property has changed since we are exposing an observable collection. If we want to react to changes we need to watch the collection and not the view model. Even previously we were in a grey area because the property itself was not exactly changing in the sense that its value remained the same and the referenced value was the one changing in fact.

We can become more strict and say that a **view model should notify when the actual value of a property changes**, if it is a reference then a new object needs to be set in order for the property to change leaving the referenced object to notify when it changes in its turn.

Same as before, we need to watch for changes, this time for collection changes. We can use our own hooks to do this, or we can use the [watchCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/watchCollection) hook.

```tsx
import React, { useCallback, useRef } from "react";
import { watchCollection } from "react-model-view-viewmodel";
import { ToDoListViewModel } from "../view-models/todo-list-view-model";

export function ToDoList(): JSX.Element {
    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchCollection(viewModel.items);

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    return (
        <>
            <button onClick={loadItems}>Load Items</button>
            {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
        </>
    )
}

interface IToDoListItemProps {
    readonly item: string;
}

function ToDoListItem({ item }: IToDoListItemProps): JSX.Element {
    return (
        <div>{item}</div>
    );
}
```

----

I don't know about you, but the application does not look that great, let's style this a bit. We will place the content in the centre in a 400px width box with a nice border and add a heading to our application.

```tsx
import React from "react";
import ReactDOM from "react-dom";
import { ToDoList } from "./components/todo-list";
import "./style.css"

ReactDOM.render(<App />, document.getElementById("app"));

function App(): JSX.Element {
    return (
        <>
            <h1>ToDo List (with MVVM)</h1>
            <div className="todo-list-app-content">
                <ToDoList />
            </div>
        </>
    );
}
```

```css
html,
body {
    margin: 0;
    padding: 0;
    height: 100%;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    display: flex;
    flex-direction: column;
}

body > div#app {
    display: flex;
    flex-direction: column;
    flex: 1 1 auto;
    margin: 10px auto;
    border: 1px solid grey;
    border-radius: 30px;
    padding: 10px 0 20px;
    width: 400px;
    overflow: hidden;
}

body > div#app > div.todo-list-app-content {
    flex: 1 1 auto;
    overflow: auto;
    padding: 0 10px;
}

body > div#app > h1 {
    margin: 0 0 20px;
    text-align: center;
    text-decoration: underline;
}
```

Now, our application has some style. Our next stop is [ToDo List App Tutorial Part 4: Adding ToDo Items](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-4:-Adding-ToDo-Items).

If you want to see the project setup, go to [ToDo List App Tutorial Part 2: Setup](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-2:-Setup).