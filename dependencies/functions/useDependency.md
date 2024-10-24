###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / useDependency hook

This hook has multiple overloads.

----

Resolves the requested dependency using the resolver in the current context.

```ts
function useDependency<T>(
  dependency: ResolvableSimpleDependency<T>
): T
```

Source reference: [`src/dependencies/UseDependency.ts:26`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/UseDependency.ts#L26).

### Generic Parameters

* **T** - The dependency type to resolve.

### Parameters

* **dependency**: [ResolvableSimpleDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)\<_T_\>  
The dependency to resolve.

### Returns: _T_

Returns the resolved dependency.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [useDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependencyResolver)
* [useViewModelDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelDependency)
* [DependencyResolverProvider](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverProvider)
* [DependencyResolverScope](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverScope)

----

Resolves the requested complex dependency using the resovler in the current context.

```ts
function useDependency<T, TAdditional extends readonly any[]>(
  dependency: ComplexDependency<T, TAdditional>,
  additionalDependencies: TAdditional
): T
```

Source reference: [`src/dependencies/UseDependency.ts:47`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/UseDependency.ts#L47).

### Generic Parameters

* **T** - The dependency type to resolve.

* **TAdditional** - A tuple representing additional parameters required by the constructor.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

### Parameters

* **dependency**: [ComplexDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)\<_T_, _TAdditional_\>  
The complex dependency to resolve.

* **additionalDependencies**: _TAdditional_  
Additional constructor arguments which also act as dependencies, if one of them changes the dependency will be reinitialized.

### Returns: _T_

Returns the resolved dependency.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [useDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependencyResolver)
* [useViewModelDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelDependency)
* [DependencyResolverProvider](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverProvider)
* [DependencyResolverScope](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverScope)