###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / DependencyResolverProvider function

Configures a dependency resolver in the context of child components.

```ts
function DependencyResolverProvider(
  props: PropsWithChildren<IDependencyResolverProviderProps>
): JSX.Element
```

Source reference: [`src/dependencies/DependencyResolverContext.ts:47`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/dependencies/DependencyResolverContext.ts#L47).

### Parameters

* **props**: [PropsWithChildren](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)\<[IDependencyResolverProviderProps](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolverProviderProps)\>

### Returns: [JSX.Element](https://react.dev/learn/writing-markup-with-jsx)

Returns the ``children`` in the context of the provided ``dependencyResolver``.

### See also

* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)