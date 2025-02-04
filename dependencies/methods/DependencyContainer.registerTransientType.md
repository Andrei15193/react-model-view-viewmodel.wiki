###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) / registerTransientType method

Registers the provided type as a transient dependency.

```ts
public registerTransientType<T>(
  type: ConfigurableDependency<T>,
  factoryCallback: DependencyFactoryCallback<T>
): DependencyContainer
```

Source reference: [`src/dependencies/DependencyContainer.ts:152`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/dependencies/DependencyContainer.ts#L152).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

* **factoryCallback**: [DependencyFactoryCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)\<_T_\>  
A callback for initializing an instace of the given type.

### Returns: [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

Returns the dependency container.