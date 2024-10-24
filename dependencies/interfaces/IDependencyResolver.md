###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IDependencyResolver interface

Represents a dependency resolver as an information expert responsible with initializing and providing requested dependencies.

```ts
interface IDependencyResolver
```

Source reference: [`src/dependencies/IDependencyResolver.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L12).

### Methods

* **[createScope](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver.createScope)** - Creates a scoped dependency resolver. All scoped configured dependencies are resolved for each scope individually,
* **[resolve](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver.resolve)** - Resolves a dependency based on its configuration, if any. All unconfigured dependencies are transient.

### Implementations

* [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

### See also

* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)