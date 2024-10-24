###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver) / createScope method

Creates a scoped dependency resolver. All scoped configured dependencies are resolved for each scope individually,
while singletons are unique from the scope that configured them downwards.

```ts
createScope(): IDependencyResolver
```

Source reference: [`src/dependencies/IDependencyResolver.ts:19`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/IDependencyResolver.ts#L19).

### Returns: [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)

Returns a scoped dependency resolver.