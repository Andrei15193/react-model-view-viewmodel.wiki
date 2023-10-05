###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / [FormFieldViewModel\<TValue\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) / constructor

Initializes a new instance of the [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) class.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) constructor.

```typescript
public constructor(config: IFormFieldViewModelConfig<TValue>)
```

### Parameters
* **config**: [FormFieldViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel)\<_TValue_\>, the form field configuration.

----

### DEPRECATED!

In future versions this constructor will be removed, switch to **config approach**.

Initializes a new instance of the [FormFieldViewModel\<_TValue_\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormFieldViewModel) class.

This is a [public](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) constructor.

```typescript
public constructor(name: string, initialValue: TValue)
```


### Parameters
* **name**: [String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String), the name of the field.
* **initialValue**: _TValue_, the initial value of the field.