###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) / registerSingletonType method

This method has multiple overloads.

----

Registers the provided type as a singleton dependency.

```ts
public registerSingletonType<T>(
  type: ConfigurableDependency<T>
): DependencyContainer
```

Source reference: [`src/dependencies/DependencyContainer.ts:42`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L42).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

### Returns: [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

Returns the dependency container.

----

Registers the provided type as a singleton dependency.

```ts
public registerSingletonType<T>(
  type: ConfigurableDependency<T>,
  factoryCallback: DependencyFactoryCallback<T>
): DependencyContainer
```

Source reference: [`src/dependencies/DependencyContainer.ts:50`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L50).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

* **factoryCallback**: [DependencyFactoryCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)\<_T_\>  
A callback for initializing an instace of the given type.

### Returns: [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

Returns the dependency container.