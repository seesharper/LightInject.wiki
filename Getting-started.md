### Introduction

### Installing 




### Terminology

* Service Type : A type that represents an abstraction of the implementing type or the implementing type itself.
* Implementing Type : The type that is associated with a service type and optionally a service name
* Default Service: A service type registered without a service name
   
## Transients
A new instance of the implementing type is returned for each service request.

```C#
var container = new ServiceContainer();
container.Register(typeof(IService),typeof(Service));
var instance = container.GetInstance<IService>();
var anotherInstance = container.GetInstance<IService>();
Assert.AreNotSame(instance,anotherInstance);
```

## Singletons
The same instance of the implementing type is returned for each service request.

```C#
var container = CreateContainer();
container.RegisterAsSingleton(typeof(ISingleton), typeof(Singleton));
var instance1 = container.GetInstance(typeof(ISingleton));
var instance2 = container.GetInstance(typeof(ISingleton));
Assert.AreSame(instance1,instance2);
```

## Open Generic Types

The container is capable of creating a closed generic type based on the generic type arguments from the service request.

```C#
var container = CreateContainer();
container.Register(typeof(IService<>), typeof(Service<>));
var instance = container.GetInstance(typeof(IService<int>));            
Assert.IsInstanceOfType(instance, typeof(Service<int>));
```

##Function Factories

The container can create a Func\<T> delegate that causes the service to be resolved when the delegate is invoked.

```C#
var container = CreateContainer();
container.Register(typeof(IService), typeof(Service));
var factory = container.GetInstance(typeof(Func<IService>));
Assert.IsInstanceOfType(factory, typeof(Func<IService>));
```
Another possibility is to manually register the function delegate to be used for the target service.

```C#
var container = CreateContainer();
container.Register<IService>(() => new Service());
var instance = container.GetInstance(typeof(IService));
Assert.IsInstanceOfType(instance, typeof(Service));
```

##Named Services

Multiple implementations of the same service type can be registered using a service name.

```C#
var container = CreateContainer();
container.Register(typeof(IFoo),typeof(Foo));
container.Register(typeof(IFoo), typeof(Foo2),"Foo2");
```

The container can also resolve all implementations of a given service type 

```C#
var instances = container.GetAllInstances(typeof (IFoo));
Assert.IsInstanceOfType(instances,typeof(IEnumerable<IFoo>));       
```

##Dependency injection

The container support only constructor based injection.

Service implementations must have ONE and only ONE public constructor 

If there are more than one implementation of a given dependency, the parameter name is used as the service name when requesting the service from the container.
