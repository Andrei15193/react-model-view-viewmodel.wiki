###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer) / resolve method

This method has multiple overloads.

----

Resolves a dependency based on its configuration, if any. All unconfigured dependencies are transient.

```ts
public resolve<T>(
  dependency: ResolvableSimpleDependency<T>
): T
```

Source reference: [`src/dependencies/DependencyContainer.ts:194`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L194).

### Generic Parameters

* **T** - The dependency type to resolve.

### Parameters

* **dependency**: [ResolvableSimpleDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)\<_T_\>  
The dependnecy to resolve.

### Returns: _T_

The resolved dependency.

----

Resolves a complex dependency. All such dependencies are transient as they require
additional dependencies on the constructor.

```ts
public resolve<T, TAdditional extends readonly any[]>(
  dependency: ComplexDependency<T, TAdditional>,
  additionalDependencies: TAdditional
): T
```

Source reference: [`src/dependencies/DependencyContainer.ts:207`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyContainer.ts#L207).

### Generic Parameters

* **T** - The dependency type to resolve.

* **TAdditional** - A tuple representing additional parameters required by the constructor.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

### Parameters

* **dependency**: [ComplexDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)\<_T_, _TAdditional_\>  
The complex dependnecy to resolve.

* **additionalDependencies**: _TAdditional_  
Additional dependencies requested by the constructor besides the dependency resolver.

### Returns: _T_

The resolved dependency.