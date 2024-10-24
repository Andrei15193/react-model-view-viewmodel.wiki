A library for developing ReactJS applications using Model-View-ViewModel, inspired by .NET.

### Overview

Model-View-ViewModel, or MVVM for short, is a User Interface architectural
pattern first introduced by Microsoft when they published Windows Presentation
Foundation. It is one of the best patterns I have worked with when it comes
to forms, as well as detail and list pages.

This is an object-oriented approach to managing state on the front-end, this
brings more than a heap of knowledge, experience and design patterns from
years of software development using this paradigm.

The library provides a few core features essential to any front-end application.

* Base implementations for **events** and **view models** making them available
  for all types of pages.

* A **form model** covering from basic to the most complex cases. Understanding
  the model can be done incrementally making it easy to get started.

* A **validation model** that can be configured for any form component along side
  validation triggers including more complex scenarios.

* A **dependency resolution** mechanism to simplify creation of different objects
  that are used in different components.

To check the library out and test things see [React MVVM on CodeSandbox](https://codesandbox.io/p/sandbox/react-mvvm-vwsqlv).
###### Go to: [Overview](#overview) | [Motivation](#motivation) | [API](#api) | [Guides and Tutorials - Getting Started](https://github.com/Andrei15193/react-model-view-viewmodel/discussions/7) | [CodeSandbox](https://codesandbox.io/p/sandbox/react-mvvm-vwsqlv)
### Motivation

I have worked with both Model-View-ViewModel and Flux-based architectures,
mostly Redux, and I was a bit surprised that there is not much interest for
MVVM in ReactJS although it is generally aknowledged that it is a very good
pattern when it comes to forms.

I wanted to try MVVM out in a ReactJS application, the opportunity for this
came on the project where we were using ReduxForm and one of our edit pages
is quite large and had to work around ReduxForm's limitations, the UI was
stuttering, we have some specific features on our edit pages that were a bit
more difficult to add into the ReduxForm state so we have everything together.

One of our forms was very slow, visibly slow, the users had a bad time with it
and we tried a number of approaches to fix it using ReduxForm. It got better,
but not by much. After these results I wanted to try an MVVM approach and see
if that will perform better, and it it. It was stellar compared to what we had
previously. One of slowest form has become the fastest, and I do mean the fastest
in the entire application, somewhere around a 4x performance improvement. No more
stutters, instant validation, it worked great.

I've done most of the implementation for MVVM on my spare time, after testing it
and seeing it work that well I've made it into a library which became React MVVM
version 1 and after using it on the project I've come to realize its limitations
and places where I would like it to be better and here we are with version 3.

The main frustrations I had with ReduxForm, but this applies to other libraries
as well as most take the same approach, is the lack of a clear form structure
which leads to really poor type safety. The structure of our forms was defined
by the components that were mounted, I do not fully understand why as the form
itself exists outside the components, like state is outside the components.

The type of values each field had was ambiguous as well, several fields contained
strings, others contained numbers and some of them (e.g. people pickers) had
objects detailing the selected value.

Validation was another big issue, this is where I took a different approach with
React MVVM, instead of validating the entire form each time a single field
changes, I added validation triggers. When you configure validation and the
validity of one field is determined by the value of another (e.g.: start/end
date pair), then you need to specify the dependency as a trigger. If either
field changes, then the validation is triggered, if any other field changes then
there is no need to revalidate.

The general idea is to minimize code that runs when editing a single field and
for the most part I think I managed to do that. There is more to talk about when
it comes to validation and form structure, check the API documentation, I've
added plenty along side code snippets.

Forms are the most challenging aspect of a front-end application, any library, architectural pattern or approach that allows for good performance, enables type
safety and is easy to extend will work for display pages and list views just as
good. In my humble opinion, that's where the decider is, your application needs
to handle forms well, whatever library or pattern is used there will perform well
for any other page in the application as they are less complex.

React MVVM provides all of the above, when you define your form you have a clear
structure, it enables type safety as much as possible, extending fields and forms
with features is easily done without compromising what was already stated. On top
of everything, it is fast. It performs very well from small to large forms.
###### Go to: [Overview](#overview) | [Motivation](#motivation) | [API](#api) | [Guides and Tutorials - Getting Started](https://github.com/Andrei15193/react-model-view-viewmodel/discussions/7) | [CodeSandbox](https://codesandbox.io/p/sandbox/react-mvvm-vwsqlv)
### API

#### **Events**
* [IEvent\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEvent)
* [IEventHandler\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IEventHandler)
* [EventDispatcher\<TSubject, TEventArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/EventDispatcher)
- [isEvent](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/isEvent)
#### **ViewModels**
* [INotifyPropertiesChanged](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyPropertiesChanged)
* [ViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModel)
- [IPropertiesChangedEvent\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEvent)
- [IPropertiesChangedEventHandler\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IPropertiesChangedEventHandler)
- [isViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/isViewModel)
#### **Forms**
* [Form\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Form)
* [IFormFieldConfig\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormFieldConfig)
* [FormField\<TValue, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormField)
* [ReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyFormCollection)
* [FormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormCollection)
* [IConfigurableFormCollection\<TSection, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IConfigurableFormCollection)
* [FormSetupCallback\<TSection, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/FormSetupCallback)
- [IFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IFormCollection)
- [IReadOnlyFormCollection\<TForm, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyFormCollection)
#### **Validation**
* [IValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidator)
* [ValidatorCallback\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidatorCallback)
* [IObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidator)
* [IValidatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidatable)
- [IValidationTriggersSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IValidationTriggersSet)
- [IReadOnlyObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObjectValidator)
- [IReadOnlyValidatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyValidatable)
- [IObjectValidatorConfig\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObjectValidatorConfig)
- [ObjectValidator\<TValidatable, TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObjectValidator)
- [Validatable\<TValidationError\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/Validatable)
#### **Validation / Triggers**
* [WellKnownValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/WellKnownValidationTrigger)
* [ValidationTrigger\<TTrigger\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTrigger)
- [ValidationTriggerSelector\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTriggerSelector)
- [ValidationTriggerSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ValidationTriggerSet)
- [ICollectionChangedValidationTriggerConfig\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedValidationTriggerConfig)
- [CollectionChangedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangedValidationTrigger)
- [ICollectionItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemValidationTriggerConfig)
- [CollectionItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionItemValidationTrigger)
- [ICollectionReorderedValidationTriggerConfig\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedValidationTriggerConfig)
- [CollectionReorderedValidationTrigger\<TItem, TCollection\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderedValidationTrigger)
- [IMapChangedValidationTriggerConfig\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedValidationTriggerConfig)
- [MapChangedValidationTrigger\<TKey, TItem, TMap\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangedValidationTrigger)
- [IMapItemValidationTriggerConfig\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapItemValidationTriggerConfig)
- [MapItemValidationTrigger\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapItemValidationTrigger)
- [ISetChangedValidationTriggerConfig\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedValidationTriggerConfig)
- [SetChangedValidationTrigger\<TItem, TSet\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangedValidationTrigger)
- [ISetItemValidationTriggerConfig\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetItemValidationTriggerConfig)
- [SetItemValidationTrigger\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetItemValidationTrigger)
- [IViewModelChangedValidationTriggerConfig\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IViewModelChangedValidationTriggerConfig)
- [ViewModelChangedValidationTrigger\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelChangedValidationTrigger)
- [resolveAllValidationTriggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/resolveAllValidationTriggers)
- [resolveValidationTriggers](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/resolveValidationTriggers)
#### **Observable Collection**
* [ReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableCollection)
* [ObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableCollection)
* [INotifyCollectionChanged\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionChanged)
* [CollectionChangeOperation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionChangeOperation)
* [INotifyCollectionReordered\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyCollectionReordered)
* [CollectionReorderOperation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/CollectionReorderOperation)
- [ICollectionChangedEvent\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedEvent)
- [ICollectionChangedEventHandler\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChangedEventHandler)
- [ICollectionReorderedEvent\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedEvent)
- [ICollectionReorderedEventHandler\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorderedEventHandler)
- [IObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableCollection)
- [IReadOnlyObservableCollection\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableCollection)
- [ICollectionChange\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionChange)
- [ICollectionItemMove\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionItemMove)
- [ICollectionReorder\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ICollectionReorder)
#### **Observable Map**
* [ReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableMap)
* [ObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableMap)
* [INotifyMapChanged\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifyMapChanged)
* [MapChangeOperation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/MapChangeOperation)
- [IMapChangedEvent\<TSubject, TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedEvent)
- [IMapChangedEventHandler\<TSubject, TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChangedEventHandler)
- [IObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableMap)
- [IReadOnlyObservableMap\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableMap)
- [IMapChange\<TKey, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IMapChange)
#### **Observable Set**
* [ReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ReadOnlyObservableSet)
* [ObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ObservableSet)
* [INotifySetChanged\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/INotifySetChanged)
* [SetChangeOperation](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SetChangeOperation)
- [IObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IObservableSet)
- [IReadOnlyObservableSet\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IReadOnlyObservableSet)
- [ISetChangedEvent\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedEvent)
- [ISetChangedEventHandler\<TSubject, TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChangedEventHandler)
- [ISetLike\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetLike)
- [ISetChange\<TItem\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ISetChange)
- [isSetLike](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/isSetLike)
#### **Dependency Handling**
* [IDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolver)
* [IDependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyContainer)
* [DependencyContainer](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyContainer)
* [useDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependency)
* [useViewModelDependency](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelDependency)
* [useDependencyResolver](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useDependencyResolver)
- [ConfigurableDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ConfigurableDependency)
- [DependencyFactoryCallback\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyFactoryCallback)
- [BasicDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/BasicDependency)
- [ComplexDependency\<T, TAdditional\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ComplexDependency)
- [ResolvableSimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ResolvableSimpleDependency)
- [SimpleDependency\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/SimpleDependency)
- [DependencyToken\<T\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyToken)
- [IDependencyResolverProviderProps](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolverProviderProps)
- [IDependencyResolverScopeProps](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/IDependencyResolverScopeProps)
- [DependencyResolverProvider](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverProvider)
- [DependencyResolverScope](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/DependencyResolverScope)
#### **React Hooks**
* [useViewModel](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModel)
* [useViewModelMemo](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useViewModelMemo)
* [useObservableCollection](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useObservableCollection)
* [useObservableMap](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useObservableMap)
* [useObservableSet](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/useObservableSet)
- [ViewModelFactory\<TViewModel\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelFactory)
- [ViewModelType\<TViewModel, TConstructorArgs\>](https://github.com/Andrei15193/react-model-view-viewmodel/wiki/ViewModelType)

###### Go to: [Overview](#overview) | [Motivation](#motivation) | [API](#api) | [Guides and Tutorials - Getting Started](https://github.com/Andrei15193/react-model-view-viewmodel/discussions/7) | [CodeSandbox](https://codesandbox.io/p/sandbox/react-mvvm-vwsqlv)