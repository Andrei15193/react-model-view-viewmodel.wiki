###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyResolverScopeProps](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolverScopeProps) / deps property

An optional set of dependencies for which the scope should be refreshed.
The contents of the array is compared at a shallow level to determine if it has changes.

Property type: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].

```ts
readonly deps?: readonly any[]
```

Source reference: [`src/dependencies/DependencyResolverContext.ts:65`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyResolverContext.ts#L65).