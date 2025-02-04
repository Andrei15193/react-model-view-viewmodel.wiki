###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / SimpleDependency\<T\> alias

Represents a simple dependnecy where any additional dependencies are resolved through the provided dependnecy resolver.

```ts
type SimpleDependency<T> = {
  new (dependencyResolver: IDependencyResolver): T;
};
```

Source reference: [`src/dependencies/IDependencyResolver.ts:175`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/dependencies/IDependencyResolver.ts#L175).

### Generic Parameters

* **T** - The simple dependency type.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)