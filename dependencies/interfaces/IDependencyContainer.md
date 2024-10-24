###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IDependencyContainer interface

Represents a dependency container for configuring and later on resolving dependencies similar to a dependency injection mechanism.

```ts
interface IDependencyContainer
```

Source reference: [`src/dependencies/IDependencyContainer.ts:75`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyContainer.ts#L75).

### Description

There are three levels for configuring dependencies.

**Singleton** - dependencies are initialized only once and each time they are requested the same instance is returned.

**Scoped** - dependencies are initialized only one for each scope. Whenever the same dependency is resolved in the same
scope, the same instance is returned. When a dependency is requested in different scopes, different instances are returned.

**Transient** - dependencies are initialized each time they are requested, this is the default for all types allowing
for seamless use of the container regardless of whether types are configured or not.

The above is exemplified using the following code snippet.

````ts
const dependencyContainer = new DependencyContainer()
  .registerSingletonType(MyFirstClass)
  .registerScopedType(MySecondClass);

const singletonInstance1 = dependencyContainer.resolve(MyFirstClass);
const singletonInstance2 = dependencyContainer.resolve(MyFirstClass);
singletonInstance1 === singletonInstance2; // true

const scope1 = dependencyContainer.createScope();
const scope2 = dependencyContainer.createScope();
const scopedInstance1 = scope1.resolve(MySecondClass);
const scopedInstance2 = scope1.resolve(MySecondClass);
const scopedInstance3 = scope2.resolve(MySecondClass);
scopedInstance1 === scopedInstance2; // true
scopedInstance1 === scopedInstance3; // false

const transient1 = dependencyContainer.resolve(MyThirdClass);
const transient2 = dependencyContainer.resolve(MyThirdClass);
transient1 === transient2; // false
````

### Methods

* **[registerInstanceToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerInstanceToToken)** - Registers the provided instance for the given token.
* **[registerScopedFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerScopedFactoryToToken)** - Registers the provided callback for the given token as a scoped dependency.
* **[registerScopedType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerScopedType)** - Registers the provided type as a scoped dependency.
* **[registerScopedTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerScopedTypeToToken)** - Registers the provided type for the given token as a scoped dependency.
* **[registerSingletonFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerSingletonFactoryToToken)** - Registers the provided callback for the given token as a singleton dependency.
* **[registerSingletonType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerSingletonType)** - Registers the provided type as a singleton dependency.
* **[registerSingletonTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerSingletonTypeToToken)** - Registers the provided type for the given token as a singleton dependency.
* **[registerTransientFactoryToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerTransientFactoryToToken)** - Registers the provided callback for the given token as a transient dependency.
* **[registerTransientType](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerTransientType)** - Registers the provided type as a transient dependency.
* **[registerTransientTypeToToken](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer.registerTransientTypeToToken)** - Registers the provided type for the given token as a transient dependency.

### Implementations

* [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [SimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)