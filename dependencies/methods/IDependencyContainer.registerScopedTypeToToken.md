###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer) / registerScopedTypeToToken method

Registers the provided type for the given token as a scoped dependency.

```ts
registerScopedTypeToToken<T>(
  token: DependencyToken<T>,
  type: ConfigurableDependency<T>
): IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:140`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L140).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **token**: [DependencyToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)\<_T_\>  
The token used to resolve dependencies.

* **type**: [ConfigurableDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)\<_T_\>  
The type to configure.

### Returns: [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)

Returns the dependency container.