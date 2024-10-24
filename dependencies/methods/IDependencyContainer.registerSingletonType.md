###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer) / registerSingletonType method

This method has multiple overloads.

----

Registers the provided type as a singleton dependency.

```ts
registerSingletonType<T>(
  type: ConfigurableDependency<T>
): IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:82`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L82).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

### Returns: [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)

Returns the dependency container.

----

Registers the provided type as a singleton dependency.

```ts
registerSingletonType<T>(
  type: ConfigurableDependency<T>,
  factoryCallback: DependencyFactoryCallback<T>
): IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:90`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L90).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

* **factoryCallback**: [DependencyFactoryCallback](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)\<_T_\>  
A callback for initializing an instace of the given type.

### Returns: [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)

Returns the dependency container.