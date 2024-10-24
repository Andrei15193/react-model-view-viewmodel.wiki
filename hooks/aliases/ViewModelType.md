###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModelType\<TViewModel, TConstructorArgs\> alias

Represents a view model type.

```ts
type ViewModelType<TViewModel extends INotifyPropertiesChanged, TConstructorArgs extends readonly any[] = []> = {
  new (...constructorArgs: TConstructorArgs): TViewModel;
};
```

Source reference: [`src/hooks/UseViewModel.ts:12`](https://github.com/Andrei15193/react-model-view-viewmodel/tree/3.0.0-rc.1/src/hooks/UseViewModel.ts#L12).

### Generic Parameters

* **TViewModel** - The type of view model.

  Type constraints: [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

* **TConstructorArgs** - The constructor parameter types, defaults to an empty tuple.

  Type constraints: [`readonly`](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html#readonly-and-const) [`any`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)[].  
  Default value: \[\].