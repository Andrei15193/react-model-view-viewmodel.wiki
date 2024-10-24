###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ComplexDependency\<T, TAdditional\> alias

Represents a complex dependency where additional dependencies are both resolved through the provided dependnecy resolver
as well as providing them as constructor parameters.

This is a more complex case where some parameters are page or component specific, such as the entity ID that is loaded.

```ts
type ComplexDependency<T, TAdditional extends readonly any[]> = {
  new (dependencyResolver: IDependencyResolver, ...additionalDependencies: TAdditional): T;
};
```

Source reference: [`src/dependencies/IDependencyResolver.ts:112`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L112).

### Generic Parameters

* **T** - The complex dependency type.

* **TAdditional** - A tuple representing additional parameters required by the constructor.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
* [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)