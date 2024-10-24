###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useViewModelDependency hook

This hook has multiple overloads.

----

Resolves the requested view model dependency and subscribes to it for changes.

This is a utility hook providing the following functionality.

````ts
const viewModel = useDependency(viewModelDependency);
useViewModel(viewModel);
````

```ts
function useViewModelDependency<TViewModel extends INotifyPropertiesChanged>(
  viewModelDependency: ResolvableSimpleDependency<TViewModel>
): TViewModel
```

Source reference: [`src/dependencies/UseViewModelDependency.ts:30`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/UseViewModelDependency.ts#L30).

### Generic Parameters

* **TViewModel** - The view model type to resolve.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Parameters

* **viewModelDependency**: [ResolvableSimpleDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)\<_TViewModel_\>  
The view model dependency to resolve.

### Returns: _TViewModel_

Returns the resolved view model which is also watched for changes.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)
* [useViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModel)

----

Resolves the requested complex view model dependency and subscribes to it for changes.

This is a utility hook providing the following functionality.

````ts
const viewModel = useDependency(viewModelDependency, additionalDependencies);
useViewModel(viewModel);
````

```ts
function useViewModelDependency<TViewModel extends INotifyPropertiesChanged, TAdditional extends readonly any[]>(
  viewModelDependency: ComplexDependency<TViewModel, TAdditional>,
  additionalDependencies: TAdditional
): TViewModel
```

Source reference: [`src/dependencies/UseViewModelDependency.ts:57`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/UseViewModelDependency.ts#L57).

### Generic Parameters

* **TViewModel** - The view model type to resolve.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TAdditional** - A tuple representing additional parameters required by the constructor.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

### Parameters

* **viewModelDependency**: [ComplexDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)\<_TViewModel_, _TAdditional_\>  
The view model dependency to resolve.

* **additionalDependencies**: _TAdditional_  
Additional constructor arguments which also act as dependencies, if one of them changes the view model will be reinitialized.

### Returns: _TViewModel_

Returns the resolved view model which is also watched for changes.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)
* [useViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModel)