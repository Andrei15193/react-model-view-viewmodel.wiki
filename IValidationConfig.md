###### [API](https://github.com/Andrei15193/react-model-view-viewmodel/wiki#api) / IValidationConfig\<TValidatableViewModel\> interface

Represents a validation config covering scenarios where one object may depend on other objects to determine their valid state.

```typescript
interface IValidationConfig<TValidatableViewModel extends IValidatable & INotifyPropertiesChanged>
```

### Template Parameters
* **TValidatableViewModel**: the type of validatable objects that is being configured. Must implement [IValidatable](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable) and [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged).

### Properties
* **[target](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig.target)**: the object that is being validated.
* **[triggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig.triggers)**: additional validation triggers, if the target or any of the triggers notify of properties changing then a validation is done on the target.
* **[watchedProperties](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationConfig.watchedProperties)**: a collection of property names to watch for. The validation is carried out only if the specified properties have changed. These come in addition to the filters that is placed on the target. The target is not validated when its [error](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable.error), [isValid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isValid) and [isInvalid](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable.isInvalid) properties change.