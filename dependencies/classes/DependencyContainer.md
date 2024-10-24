###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DependencyContainer class

Represents a dependency container for configuring and later on resolving dependencies similar to a dependency injection mechanism.

Implements [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer), [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver).

```ts
class DependencyContainer
    implements IDependencyContainer, IDependencyResolver
```

Source reference: [`src/dependencies/DependencyContainer.ts:9`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L9).

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.constructor)** - Initializes a new instance of the [`DependencyContainer`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) class.

### Methods

* **[createScope](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.createScope)** - Creates a scoped dependency resolver. All scoped configured dependencies are resolved for each scope individually,
* **[registerInstanceToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerInstanceToToken)** - Registers the provided instance for the given token.
* **[registerScopedFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerScopedFactoryToToken)** - Registers the provided callback for the given token as a scoped dependency.
* **[registerScopedType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerScopedType)** - Registers the provided type as a scoped dependency.
* **[registerScopedTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerScopedTypeToToken)** - Registers the provided type for the given token as a scoped dependency.
* **[registerSingletonFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerSingletonFactoryToToken)** - Registers the provided callback for the given token as a singleton dependency.
* **[registerSingletonType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerSingletonType)** - Registers the provided type as a singleton dependency.
* **[registerSingletonTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerSingletonTypeToToken)** - Registers the provided type for the given token as a singleton dependency.
* **[registerTransientFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerTransientFactoryToToken)** - Registers the provided callback for the given token as a transient dependency.
* **[registerTransientType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerTransientType)** - Registers the provided type as a transient dependency.
* **[registerTransientTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.registerTransientTypeToToken)** - Registers the provided type for the given token as a transient dependency.
* **[resolve](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer.resolve)** - Resolves a dependency based on its configuration, if any. All unconfigured dependencies are transient.

### Inheritance Hierarchy

* **DependencyContainer**