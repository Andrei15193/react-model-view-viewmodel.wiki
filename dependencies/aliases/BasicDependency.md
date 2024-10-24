###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / BasicDependency\<T\> alias

Represents a basic dependency where the constructor does not require a resolver or any other dependencies
to create an instance.

```ts
type BasicDependency<T> = {
  new (): T;
};
```

Source reference: [`src/dependencies/IDependencyResolver.ts:78`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L78).

### Generic Parameters

* **T** - The basic dependency type.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)