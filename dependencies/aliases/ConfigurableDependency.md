###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ConfigurableDependency\<T\> alias

Represents a configurable dependency.

```ts
type ConfigurableDependency<T>
= BasicDependency<T>
| SimpleDependency<T>;
```

Source reference: [`src/dependencies/IDependencyContainer.ts:17`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L17).

### Generic Parameters

* **T** - The configurable dependency type.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [BasicDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/BasicDependency)
* [SimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SimpleDependency)
* [ComplexDependency\<T, TAdditional\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)
* [DependencyToken\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)