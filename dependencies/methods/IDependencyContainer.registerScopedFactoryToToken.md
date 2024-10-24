###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer) / registerScopedFactoryToToken method

Registers the provided callback for the given token as a scoped dependency.

```ts
registerScopedFactoryToToken<T>(
  token: DependencyToken<T>,
  factoryCallback: DependencyFactoryCallback<T>
): IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:148`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L148).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **token**: [DependencyToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)\<_T_\>  
The token used to resolve dependencies.

* **factoryCallback**: [DependencyFactoryCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)\<_T_\>  
A callback for initializing an instace of the given type.

### Returns: [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)

Returns the dependency container.