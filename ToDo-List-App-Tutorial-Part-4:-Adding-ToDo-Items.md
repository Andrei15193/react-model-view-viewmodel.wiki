Alright, in [ToDo List App Tutorial Part 3: Adding a List of Items](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-3:-Adding-a-List-of-Items) we've gotten started with the very basics of [react-model-view-viewmodel](https://www.npmjs.com/package/react-model-view-viewmodel). We have written our first view model, we've seen how to instantiate it, use hooks to watch for changes as well as had an introduction to the [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection).

It's time to move forward and learn about forms and how they are implemented in [react-model-view-viewmodel](https://www.npmjs.com/package/react-model-view-viewmodel). We will refine our todo items to contain both a description and a state and allow users to add items.

First, we will refine our todo items. We will create a 3rd folder at the root of our source files named `models` where we will create two files, one for the items themselves and another for their state which will be an `enum`.

```ts
import type { ToDoItemState } from "./to-do-item-state";

export class ToDoItem {
    public constructor(description: string, state: ToDoItemState) {
        this.description = description;
        this.state = state;
    }

    public readonly description: string;

    public readonly state: ToDoItemState;
}
```

```ts
export enum ToDoItemState {
    ToDo,
    InProgress,
    Done
}
```

Let's update the todo list view model as well.

```ts
import type { IObservableCollection, IReadOnlyObservableCollection } from "react-model-view-viewmodel";
import { observableCollection, ViewModel } from "react-model-view-viewmodel";
import { ToDoItemState } from "../models/to-do-item-state";
import { ToDoItem } from "../models/todo-item";

export class ToDoListViewModel extends ViewModel {
    private readonly _items: IObservableCollection<ToDoItem> = observableCollection<ToDoItem>();

    public get items(): IReadOnlyObservableCollection<ToDoItem> {
        return this._items;
    }

    public load(): void {
        this._items.push(
            new ToDoItem("I want", ToDoItemState.ToDo),
            new ToDoItem("to break", ToDoItemState.InProgress),
            new ToDoItem("free", ToDoItemState.Done)
        );
    }
}
```

And finally, the view itself. We will display the state of each item as well and use different colours.

```tsx
import React, { useCallback, useRef } from "react";
import { watchCollection } from "react-model-view-viewmodel";
import { ToDoItemState } from "../models/to-do-item-state";
import { ToDoItem } from "../models/todo-item";
import { ToDoListViewModel } from "../view-models/todo-list-view-model";

export function ToDoList(): JSX.Element {
    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchCollection(viewModel.items);

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    return (
        <>
            <button onClick={loadItems}>Load Items</button>
            <div className="todo-list">
                {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
            </div>
        </>
    )
}

export interface IToDoListItemProps {
    readonly item: ToDoItem;
}

function ToDoListItem({ item }: IToDoListItemProps): JSX.Element {
    return (
        <div className="todo-list-item">
            {item.description}
            <ToDoListItemState state={item.state} />
        </div>
    );
}

interface IToDoListItemStateProps {
    readonly state: ToDoItemState;
}

function ToDoListItemState({ state }: IToDoListItemStateProps): JSX.Element | null {
    switch (state) {
        case ToDoItemState.ToDo:
            return (
                <div className="todo-list-item-state-todo">To do</div>
            );

        case ToDoItemState.InProgress:
            return (
                <div className="todo-list-item-state-in-progress">Doing</div>
            );

        case ToDoItemState.Done:
            return (
                <div className="todo-list-item-state-done">Done</div>
            );

        default:
            return null;
    }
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

body > div#app h1 {
    margin: 0 0 20px;
    text-align: center;
    text-decoration: underline;
}

body > div#app > div.todo-list-app-content {
    flex: 1 1 auto;
    overflow: auto;
    padding: 0 10px;
}

body > div#app > div.todo-list-app-content div.todo-list {
    margin-top: 5px;
}

body > div#app > div.todo-list-app-content div.todo-list-item {
    padding: 3px;
    font-size: 12pt;
}

body > div#app > div.todo-list-app-content div.todo-list-item div.todo-list-item-state-todo {
    font-size: 10pt;
    color: darkcyan;
}

body > div#app > div.todo-list-app-content div.todo-list-item div.todo-list-item-state-in-progress {
    font-size: 10pt;
    color: green;
}

body > div#app > div.todo-list-app-content div.todo-list-item div.todo-list-item-state-done {
    font-size: 10pt;
    color: darkblue;
}
```

----

Now that that's done, it's time to create a form. As before, we can use the base implementation provided by the library and inherit [FormFieldCollectionViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldCollectionViewModel) to create our form or we can make base implementation from scratch. Generally speaking, we want to define our forms in an explicit way so that we can take advantage of TypeScript's type checking as well as knowing what fields we have and what type of field we have (text, checkbox, drop downs and so on).

Our form will be rather simple, we only have two fields. The description and the state.

```ts
import type { IFormFieldViewModel } from "react-model-view-viewmodel";
import { FormFieldCollectionViewModel } from "react-model-view-viewmodel";
import { ToDoItemState } from "../models/to-do-item-state";

export class ToDoItemFormViewModel extends FormFieldCollectionViewModel {
    public constructor() {
        super();
        this.description = this.addField("Description", "");
        this.state = this.addField("State", ToDoItemState.ToDo);
    }

    public readonly description: IFormFieldViewModel<string>;

    public readonly state: IFormFieldViewModel<ToDoItemState>;
}
```

Next we will define a view model that aggregates the form view model and exposes a `save` method. We will be using local storage to store our items for simplicity.

```ts
import { ViewModel } from "react-model-view-viewmodel";
import { ToDoItem } from "../models/todo-item";
import { ToDoItemFormViewModel } from "./todo-item-form-view-model";

export class AddToDoItemViewModel extends ViewModel {
    public readonly form: ToDoItemFormViewModel = new ToDoItemFormViewModel();

    public save(): void {
        const newToDoItem = new ToDoItem(this.form.description.value, this.form.state.value);
        const todoItems: ToDoItem[] = JSON.parse(localStorage.getItem("todo-items") || "[]");
        todoItems.unshift(newToDoItem);
        localStorage.setItem("todo-items", JSON.stringify(todoItems));
    }
}
```

Next we will define the form itself. This is where MVVM really comes into play as we will be binding our fields through event handlers on the `input` element. This is a key difference from the Flux architecture as our inputs will work directly with our view models rather than dispatch actions that go through all the stores (or reducers) that will not handle these actions because it does not interest them. Instead of a global event bus where a great number of observers watch for any kind of action dispatch, we are working only with one view model which in most cases will indeed have state changes as we type something in our input. This is one of the major issues of Flux, good thing we don't have this in MVVM.

This is just the todo item form.

```tsx
import type { ChangeEventHandler } from "react";
import React, { useCallback } from "react";
import { watchViewModel } from "react-model-view-viewmodel";
import { ToDoItemState } from "../models/to-do-item-state";
import { ToDoItemFormViewModel } from "../view-models/todo-item-form-view-model";

export interface IToDoItemFormProps {
    readonly form: ToDoItemFormViewModel;
}

export function ToDoItemForm({ form }: IToDoItemFormProps): JSX.Element {
    watchViewModel(form.description);
    watchViewModel(form.state);

    const descriptionChangedCallback: ChangeEventHandler<HTMLInputElement> = useCallback(
        (event) => { form.description.value = event.target.value; },
        [form.description]
    );

    const stateChangedCallback: ChangeEventHandler<HTMLSelectElement> = useCallback(
        (event) => { form.state.value = Number(event.target.value); },
        [form.state]
    );

    return (
        <div className="form">
            <div className="form-group">
                <label htmlFor={form.description.name}>{form.description.name}</label>
                <input id={form.description.name} name={form.description.name} value={form.description.value} onChange={descriptionChangedCallback} />
            </div>
            <div className="form-group">
                <label htmlFor={form.state.name}>{form.state.name}</label>
                <select id={form.state.name} name={form.state.name} value={form.state.value} onChange={stateChangedCallback}>
                    <option value={ToDoItemState.ToDo}>To do</option>
                    <option value={ToDoItemState.InProgress}>Doing</option>
                    <option value={ToDoItemState.Done}>Done</option>
                </select>
            </div>
        </div>
    );
}
```

Some repetitive code can already be noticed, this can be subject to later refactoring. We will use this component in our add todo item form which will include the respective view model as well.

```tsx
import React, { useCallback, useRef } from "react";
import { AddToDoItemViewModel } from "../view-models/add-todo-item-view-model";
import { ToDoItemForm } from "./todo-item-form";

export function AddToDoItemForm(): JSX.Element {
    const { current: viewModel } = useRef(new AddToDoItemViewModel());

    const addCallback = useCallback(() => { viewModel.save(); }, []);

    return (
        <>
            <ToDoItemForm form={viewModel.form} />
            <div>
                <button onClick={addCallback}>Add</button>
            </div>
        </>
    );
}
```

This would be of no help if we didn't find a way to display this form, normally we would use a router for this and have different pages for this. For simplicity, we will use component state to show or hide either the buttons on the list or the add form.

```tsx
export function ToDoList(): JSX.Element {
    const [showAddForm, setShowAddForm] = useState(false);

    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchCollection(viewModel.items);

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    const showAddFormCallback = useCallback(() => setShowAddForm(true), []);

    return (
        <>
            {!showAddForm && <>
                <button onClick={loadItems}>Load Items</button>
                <button onClick={showAddFormCallback}>Add</button>
            </>}
            {showAddForm && <AddToDoItemForm />}
            <div className="todo-list">
                {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
            </div>
        </>
    )
}
```

This is great, we can now click the Add button and show the form, we can play with it and see that it works. Everything is fine with one minor issue. Once we get to the add todo item form, we have no way of getting back and when we click on the add button on the form, nothing happens. We can see that the items are being added in local storage, but that's not the place where we want to be looking for them.

It should come to no surprise, we use events for a lot of things on the UI, and view models are no exception from this. The way a view model communicates that something has happened, e.g.: a property has changed, an operation has finished, is through events. Our view model saves the new item, but it does not tell us about it, what we need to do is expose an [IEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent) that will be raised after the save operation completes. We will make use of the [DispatchEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DispatchEvent) implementation as it is enough for everything we need. Yeah, we really have everything we need with this library, including form validation, but more on that later.

```ts
private readonly _saved: DispatchEvent = new DispatchEvent();

public get saved(): IEvent {
    return this._saved;
}
```

You can probably already see a pattern here, we did exactly the same thing with our [IObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection). Inside the view model we use an interface that allows us to mutate the collection while we are exposing a read-only interface for everyone else. Same here, we do not want anyone else to be able to raise the `saved` event.

When the save operation is completed, we only need notify the observers that the operation completed.

```ts
public save(): void {
    const newToDoItem = new ToDoItem(this.form.description.value, this.form.state.value);
    const todoItems: ToDoItem[] = JSON.parse(localStorage.getItem("todo-items") || "[]");
    todoItems.unshift(newToDoItem);
    localStorage.setItem("todo-items", JSON.stringify(todoItems));

    this._saved.dispatch(this);
}
```

Our next step is to listen to this event and further more notify components that use the `AddToDoItemForm` component that something has happened. Again, this is not how these things are generally done, instead of propagating events through callbacks we would normally trigger a route navigation which in turn will unload some components and load others. For simplicity we will propagate events, later on we can add routes and see how things change.

Similar to when we had to watch for view model changes or collection changes, we can use hooks provided by React or we can use [watchEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/watchEvent) that is provided with the library. The callback we pass to this hook is not part of the dependencies in order to simplify how we write event handlers.

```tsx
import React, { useCallback, useRef } from "react";
import { watchEvent } from "react-model-view-viewmodel";
import { AddToDoItemViewModel } from "../view-models/add-todo-item-view-model";
import { ToDoItemForm } from "./todo-item-form";

export interface IAddToDoItemFormProps {
    readonly onSave?: () => void;
    readonly onCancel?: () => void;
}

export function AddToDoItemForm({ onSave, onCancel }: IAddToDoItemFormProps): JSX.Element {
    const { current: viewModel } = useRef(new AddToDoItemViewModel());

    const addCallback = useCallback(() => { viewModel.save(); }, []);
    const cancelCallback = useCallback(() => { onCancel && onCancel(); }, []);

    watchEvent(viewModel.saved, () => { onSave && onSave(); })

    return (
        <>
            <ToDoItemForm form={viewModel.form} />
            <div>
                <button onClick={addCallback}>Add</button>
                <button onClick={cancelCallback}>Cancel</button>
            </div>
        </>
    );
}
```

And finally, we can pass callbacks to the form that will hide it and reload the items in our list.

```tsx
export function ToDoList(): JSX.Element {
    const [showAddForm, setShowAddForm] = useState(false);

    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchCollection(viewModel.items);

    const loadItems = useCallback(() => viewModel.load(), [viewModel]);

    const showAddFormCallback = useCallback(() => setShowAddForm(true), []);

    const reloadItems = useCallback(() => { setShowAddForm(false); viewModel.load(); }, [viewModel])

    return (
        <>
            {!showAddForm && <>
                <button onClick={loadItems}>Load Items</button>
                <button onClick={showAddFormCallback}>Add</button>
            </>}
            {showAddForm && <AddToDoItemForm onSave={reloadItems} onCancel={reloadItems} />}
            <div className="todo-list">
                {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
            </div>
        </>
    )
}
```

The only thing left to do is to change the `load` method in our todo list view model so that it loads our items from the local storage and we will be able to see them.

```ts
import type { IObservableCollection, IReadOnlyObservableCollection } from "react-model-view-viewmodel";
import { observableCollection, ViewModel } from "react-model-view-viewmodel";
import { ToDoItem } from "../models/todo-item";

export class ToDoListViewModel extends ViewModel {
    private readonly _items: IObservableCollection<ToDoItem> = observableCollection<ToDoItem>();

    public get items(): IReadOnlyObservableCollection<ToDoItem> {
        return this._items;
    }

    public load(): void {
        const todoItems: ToDoItem[] = JSON.parse(localStorage.getItem("todo-items") || "[]");
        this._items.reset(...todoItems);
    }
}
```

We can do one minor change, we can load the items when the todo list component is mounted and remove the Load Items button. This should make the interface a bit cleaner.

```tsx
export function ToDoList(): JSX.Element {
    const [showAddForm, setShowAddForm] = useState(false);

    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchCollection(viewModel.items);

    const showAddFormCallback = useCallback(() => { setShowAddForm(true) }, []);

    const reloadItems = useCallback(() => { setShowAddForm(false); viewModel.load(); }, [viewModel]);

    useEffect(() => { viewModel.load(); }, []);

    return (
        <>
            {!showAddForm && <button onClick={showAddFormCallback}>Add</button>}
            {showAddForm && <AddToDoItemForm onSave={reloadItems} onCancel={reloadItems} />}
            <div className="todo-list">
                {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} />)}
            </div>
        </>
    )
}
```

This is looking great so far! We will continue with [ToDo List App Tutorial Part 5: Editing a ToDo Item](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-5:-Editing-a-ToDo-Item).