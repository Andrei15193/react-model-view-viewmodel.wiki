###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / ViewModelType\<TViewModel\> type

Represents a view model type that has a default constructor.

```typescript
type ViewModelType<
    TViewModel extends INotifyPropertiesChanged,
    TConstructorArgs extends readonly any[] = []
> = {
    new(...constructorArgs: TConstructorArgs): TViewModel;
}
```

### Template Parameters
* **TViewModel**: the type of view model to create. Must implement [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).
* **TConstructorArgs**: the constructor parameter types, defaults to empty tuple.