With [ToDo List App Tutorial Part 7: Adding Form Validation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ToDo-List-App-Tutorial-Part-7:-Adding-Form-Validation) completed, our application is quite complete. What would be useful is to have a way to filter the todo items in case our list gets too big or we just don't seem to be finding the item we are looking for.

To do this, we will add a `filter` property on our todo list view model and filter the items as this property changes.

```ts
import type { IObservableCollection, IReadOnlyObservableCollection } from "react-model-view-viewmodel";
import { observableCollection, ViewModel } from "react-model-view-viewmodel";
import { ToDoItem } from "../models/todo-item";
import { ToDoItemViewModel } from "./todo-item-view-model";

export class ToDoListViewModel extends ViewModel {
    private _allItems: readonly ToDoItemViewModel[] = [];
    private _filter: string = "";
    private readonly _items: IObservableCollection<ToDoItemViewModel> = observableCollection<ToDoItemViewModel>();

    public get items(): IReadOnlyObservableCollection<ToDoItemViewModel> {
        return this._items;
    }

    public get filter(): string {
        return this._filter;
    }

    public set filter(value: string) {
        if (this._filter !== value) {
            this._filter = value || "";
            this.notifyPropertiesChanged("filter");
            this._filterItems();
        }
    }

    public load(): void {
        const todoItems: ToDoItem[] = JSON.parse(localStorage.getItem("todo-items") || "[]");
        this._allItems = todoItems.map((todoItem, index) => new ToDoItemViewModel(index, todoItem));
        this._filterItems();
    }

    private _filterItems(): void {
        const filteredItems = this._filter.length === 0
            ? this._allItems
            : this._allItems.filter(item => item.description.toLocaleLowerCase().includes(this._filter.toLocaleLowerCase()));
        this._items.reset(...filteredItems);
    }
}
```

Next, we will update the component with an input component and bind it to our new property. This is not a [IFormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldViewModel), it's a plain `string` property. Do not forget to watch the view model for changes!

```ts
export function ToDoList(): JSX.Element {
    const [selectedIndex, setSelectedIndex] = useState<number | undefined>(undefined);
    const [showAddForm, setShowAddForm] = useState(false);

    const { current: viewModel } = useRef(new ToDoListViewModel());
    watchViewModel(viewModel);
    watchCollection(viewModel.items);

    const showAddFormCallback = useCallback(() => { setShowAddForm(true) }, []);

    const reloadItems = useCallback(() => { setShowAddForm(false); setSelectedIndex(undefined); viewModel.load(); }, [viewModel]);

    const filterChangedCallback: ChangeEventHandler<HTMLInputElement> = useCallback(
        event => { viewModel.filter = event.target.value; },
        [viewModel]
    );

    useEffect(() => { viewModel.load(); }, []);

    if (selectedIndex !== undefined)
        return (
            <EditToDoItemForm itemIndex={selectedIndex} onSave={reloadItems} onDelete={reloadItems} onCancel={reloadItems} />
        );
    else
        return (
            <>
                <div className="form-group">
                    <input value={viewModel.filter} onChange={filterChangedCallback} />
                </div>
                {!showAddForm && <button onClick={showAddFormCallback}>Add</button>}
                {showAddForm && <AddToDoItemForm onSave={reloadItems} onCancel={reloadItems} />}
                <div className="todo-list">
                    {viewModel.items.map((item, index) => <ToDoListItem key={index} item={item} selectItem={() => setSelectedIndex(index)} />)}
                </div>
            </>
        );
}
```

Pretty easy, right? We can improve this a bit and introduce a hook that is made available with the library. So far, when we required a view model we either created one with `useRef` or requested one through the component props. Generally, when we create a view model we will most likely be watching it for changes as well, we can simplify our code with [useViewModelType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelType) (or [useViewModelFactory](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelFactory)) that integrates the instantiation of the view model and event subscription in one go. It is optimized to not create a new instance every time the hook is being called like we currently have.

Instead of our instantiation here.

```ts
const { current: viewModel } = useRef(new ToDoListViewModel());
watchViewModel(viewModel);
```

We can write it like this.

```ts
const viewModel = useViewModelType(ToDoListViewModel);
```

The [useViewModelType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelType) hook requires a class as a parameter that can be initialized using a parameterless constructor, for more complex scenarios where the constructor is parametrized or a specific subclass of a view model is required you can use [useViewModelFactory](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelFactory) which requires a factory callback.

This is it for this tutorial, the code can still be improved, there is no doubt about it. To see the full code of the application you can go to [Andrei15193](https://github.com/Andrei15193) / [react-model-view-viewmodel-sample-todo-list](https://github.com/Andrei15193/react-model-view-viewmodel-sample-todo-list). For the library documentation head over to [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api).

I hope you enjoyed your stay here, happy coding!