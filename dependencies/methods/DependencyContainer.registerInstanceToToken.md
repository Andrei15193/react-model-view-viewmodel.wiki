###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) / registerInstanceToToken method

Registers the provided instance for the given token.

```ts
public registerInstanceToToken<T>(
  token: DependencyToken<T>,
  instance: T
): DependencyContainer
```

Source reference: [`src/dependencies/DependencyContainer.ts:65`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.2/src/dependencies/DependencyContainer.ts#L65).

### Generic Parameters

* **T** - The dependency type to configure.

### Parameters

* **token**: [DependencyToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)\<_T_\>  
The token used to resolve dependencies.

* **instance**: _T_  
The instance to return when resolving the dependency token.

### Returns: [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

Returns the dependency container.