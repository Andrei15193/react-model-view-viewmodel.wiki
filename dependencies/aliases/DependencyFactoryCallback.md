###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DependencyFactoryCallback\<T\> alias

Represents a callback for initializing dependencies.

```ts
type DependencyFactoryCallback<T>
  = (dependecyResolver: IDependencyResolver) => T;
```

Source reference: [`src/dependencies/IDependencyContainer.ts:30`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L30).

### Generic Parameters

* **T** - The dependency type that is resolved.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)