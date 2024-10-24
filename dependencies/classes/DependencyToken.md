###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DependencyToken\<T\> class

Represents a dependency token for which types, factories or instances can be configured.

This is an abstraction where definitions cannot be configured directly, such as interfaces.
Instead binding an interface to an implementation, a dependency token is configured for
an implementation.

```ts
class DependencyToken<T>
```

Source reference: [`src/dependencies/IDependencyResolver.ts:131`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L131).

### Generic Parameters

* **T** - The type that is associated with the dependency token.

### Constructors

* **[constructor](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken.constructor)** - Initializes a new instance of the [`DependencyToken<T>`](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken) class.

### Properties

* `readonly` **[description](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken.description)** - Gets the dependency token textual description.

### Methods

* **[toString](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken.toString)** - Gets the string representation of the dependency token.

### Inheritance Hierarchy

* **DependencyToken\<T\>**

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)