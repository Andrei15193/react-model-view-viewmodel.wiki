###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) / registerTransientFactoryToToken method

Registers the provided callback for the given token as a transient dependency.

```ts
public registerTransientFactoryToToken<T>(
  token: DependencyToken<T>,
  factoryCallback: DependencyFactoryCallback<T>
): DependencyContainer
```

Source reference: [`src/dependencies/DependencyContainer.ts:178`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L178).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **token**: [DependencyToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)\<_T_\>  
The token used to resolve dependencies.

* **factoryCallback**: [DependencyFactoryCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)\<_T_\>  
A callback for initializing an instace of the given type.

### Returns: [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

Returns the dependency container.