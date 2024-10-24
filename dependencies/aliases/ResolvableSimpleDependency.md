###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ResolvableSimpleDependency\<T\> alias

Represents a resolvable dependency, this being an already resolved instance which is returned immediatelly,
a dependency token, a basic or a simple dependency.

Resolvable dependencies provide an option where a dependency is resolved, but if there is an edge case where
said dependency was already resolved in a different way, it is provided through the same call allowing for
different use cases.

```ts
type ResolvableSimpleDependency<T>
= Exclude<T, Function>
| DependencyToken<T>
| BasicDependency<T>
| SimpleDependency<T>;
```

Source reference: [`src/dependencies/IDependencyResolver.ts:64`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L64).

### Generic Parameters

* **T** - The resolvable dependency type.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [BasicDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/BasicDependency)
* [SimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SimpleDependency)
* [ComplexDependency\<T, TAdditional\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)
* [DependencyToken\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)