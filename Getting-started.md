### Introduction

LightInject is an ultra lightweight IoC container that supports the most common features expected from a service container.

LightInject is very fast, take a look here for a comparison with other containers.

LightInject has a test suite that covers 99% percent of the code.

The examples throughout this document will demonstrate each feature.

### Installing 

```
PM> Install-Package LightInject
```
This will install a single code file (ServiceContainer.cs) into your project.


### Terminology

* Service Type : A type that represents an abstraction of the implementing type or the implementing type itself.
* Implementing Type : The type that implements the service type.
* Default Service: A service type registered without a service name

### Restrictions

* All service implementations must have ONE and only ONE public constructor
* Dependency injection is only possible through this ONE public constructor.
* The constructor parameter type and name is to resolve dependencies.
    
## Transients
A new instance of the implementing type is returned for each service request.

```C#
container.Register(typeof(IService),typeof(Service));
var instance = container.GetInstance<IService>();
var anotherInstance = container.GetInstance<IService>();
Assert.AreNotSame(instance,anotherInstance);
```

## Singletons
The same instance of the implementing type is returned for each service request.

```C#
container.RegisterAsSingleton(typeof(ISingleton), typeof(Singleton));
var instance1 = container.GetInstance(typeof(ISingleton));
var instance2 = container.GetInstance(typeof(ISingleton));
Assert.AreSame(instance1,instance2);
```

## Open Generic Types

The container is capable of creating a closed generic type based on the generic type arguments from the service request.

```C#
container.Register(typeof(IService<>), typeof(Service<>));
var instance = container.GetInstance(typeof(IService<int>));            
Assert.IsInstanceOfType(instance, typeof(Service<int>));
```

##Function Factories

The container can create a Func\<T> delegate that causes the service to be resolved when the delegate is invoked.

```C#
container.Register(typeof(IService), typeof(Service));
var factory = container.GetInstance(typeof(Func<IService>));
Assert.IsInstanceOfType(factory, typeof(Func<IService>));
```
Another possibility is to manually register the function delegate to be used for the target service.

```C#
container.Register<IService>(() => new Service());
var instance = container.GetInstance(typeof(IService));
Assert.IsInstanceOfType(instance, typeof(Service));
```

##Named Services

Services can be registered using a service name and multiple implementing types can be registered 
for the same service type by using a unique name (case insensitive).

```C#
container.Register(typeof(IService),typeof(Service),"SomeService");
object instance = container.GetInstance<IService>("SomeService");
Assert.IsInstanceOfType(instance, typeof(Service));
```

If the service name is unknown, the default instance will be returned.

```C#
var instance = container.GetInstance<IService>("SomeInvalidServiceName");
Assert.IsInstanceOfType(instance,typeof(Service)); 
```

The container can also resolve all implementations of a given service type 

```C#
container.Register(typeof(IFoo),typeof(Foo));
container.Register(typeof(IFoo), typeof(Foo2),"Foo2");
var instances = container.GetAllInstances(typeof (IFoo));
Assert.IsInstanceOfType(instances,typeof(IEnumerable<IFoo>));       
```

##Extension Point

The service container has ONE extension point identified by the IFactory interface.

**Warning:** 
Think carefully about implementing this interface as it creates a binary dependency to this service container.

```C#
    /// <summary>
    /// Represents a factory class that is capable of returning an object instance.
    /// </summary>    
    public interface IFactory
    {
        /// <summary>
        /// Returns an instance of the given type indicated by the <paramref name="serviceRequest"/> 
        /// </summary>        
        /// <returns>An object instance corresponding to the <param name="serviceRequest"/></returns>
        object GetInstance(ServiceRequest serviceRequest);

        /// <summary>
        /// Determines if this factory can return an instance of the given <paramref name="serviceType"/> and <paramref name="serviceName"/>/>
        /// </summary>
        /// <param name="serviceType">The type of the requested service.</param>
        /// <param name="serviceName">The name of the requested service.</param>
        /// <returns><b>true</b>, if the instance can be created, otherwise <b>false</b></returns>
        bool CanGetInstance(Type serviceType, string serviceName);
    }
```

The IFactory interface can be used in two scenarios

* Return a service instance that is unknown to the service container.

* Return a service instance that is already known to the service container.

Passed to the **GetInstance** method is an instance of the **ServiceRequest** class.

```C#
    /// <summary>
    /// Contains information about a service request passed to an <see cref="IFactory"/> instance.
    /// </summary>
    public class ServiceRequest
    {
        /// <summary>
        /// Determines if the service request can be resolved by the underlying container.  
        /// </summary>
        public bool CanProceed { get { return Proceed != null; } }

        /// <summary>
        /// Gets the requested service type.
        /// </summary>
        public Type ServiceType { get; internal set; }

        /// <summary>
        /// Gets the requested service name.
        /// </summary>
        public string ServiceName { get; internal set; }

        /// <summary>
        /// Proceed with resolving the service request.
        /// </summary>
        public Func<object> Proceed { get; internal set; }
    }

```

The **CanProceed** property can be used to check if the underlying container knows how to resolve the service request.

This property will be **false** for unknown services and **true** for known services.

```C#
public class ServiceFactory : IFactory
{
    public object GetInstance(ServiceRequest serviceRequest)
    {
        if (serviceRequest.CanProceed)
            //Alternatively return something else like a decorator or a proxy 
            //based on the instance resolved by the container 
            return serviceRequest.Proceed();
        
        //Manually resolved service 
        return new Service();
    }

    public bool CanGetInstance(Type serviceType, string serviceName)
    {
        return typeof (IService) == serviceType;
    }
}
```

**NOTE**: **IFactory** implementations are treated like singleton services and MUST ensure thread safety. 



