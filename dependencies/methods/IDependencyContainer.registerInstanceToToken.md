###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer) / registerInstanceToToken method

Registers the provided instance for the given token.

```ts
registerInstanceToToken<T>(
  token: DependencyToken<T>,
  instance: T
): IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:99`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L99).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **token**: [DependencyToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)\<_T_\>  
The token used to resolve dependencies.

* **instance**: _T_  
The instance to return when resolving the dependency token.

### Returns: [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)

Returns the dependency container.