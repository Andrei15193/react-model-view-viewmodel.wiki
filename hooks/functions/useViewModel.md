###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useViewModel hook

This hook has multiple overloads.

----

Watches the given view model for property changes.

```ts
function useViewModel<TViewModel extends undefined | null | INotifyPropertiesChanged>(
  viewModel: TViewModel
): TViewModel
```

Source reference: [`src/hooks/UseViewModel.ts:22`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseViewModel.ts#L22).

### Generic Parameters

* **TViewModel** - The type of view model.

  Type constraints: [`undefined`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined) | [`null`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null) | [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters

* **viewModel**: _TViewModel_  
The view model to watch.

### Returns: _TViewModel_

Returns the provided view model instance.

----

Creates a new instance of a view model of the given type and watches for property changes.

```ts
function useViewModel<TViewModel extends INotifyPropertiesChanged>(
  viewModelType: ViewModelType<TViewModel, []>
): TViewModel
```

Source reference: [`src/hooks/UseViewModel.ts:30`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseViewModel.ts#L30).

### Generic Parameters

* **TViewModel** - The type of view model.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters

* **viewModelType**: [ViewModelType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelType)\<_TViewModel_, \[\]\>  
The view model class declaration to instantiate.

### Returns: _TViewModel_

Returns the created view model instance.

----

Creates a new instance of a view model of the given type and watches for property changes, constructor arguments act as dependencies.

```ts
function useViewModel<TViewModel extends INotifyPropertiesChanged, TConstructorArgs extends readonly any[]>(
  viewModelType: ViewModelType<TViewModel, TConstructorArgs>,
  constructorArgs: TConstructorArgs
): TViewModel
```

Source reference: [`src/hooks/UseViewModel.ts:40`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseViewModel.ts#L40).

### Generic Parameters

* **TViewModel** - The type of view model.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TConstructorArgs** - The constructor parameter types.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

### Parameters

* **viewModelType**: [ViewModelType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelType)\<_TViewModel_, _TConstructorArgs_\>  
The view model class declaration to instantiate.

* **constructorArgs**: _TConstructorArgs_  
The constructor arguments used for initialization, whenever these change a new instance is created.

### Returns: _TViewModel_

Returns the created view model instance.