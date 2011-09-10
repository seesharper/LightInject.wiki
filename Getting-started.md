### Configuration

The service container needs to know about the relationship between service types and their corresponding implementations.

A service type is an interface or any other class that represents an abstraction of the implementing type.

The easiest way to configure **LightInject** is not to configure it at all. This will cause the container to scan the assemblies currently in the application domain and build a map based on the types present in those assemblies.

This means that we can start using the container by simply doing this:

```C#
var container = new ServiceContainer();
IService service = container.GetInstance<IService>();
```

That is actually all the code we need to write in order to start using the container.

The only thing that is required for this to work is that we have an implementation for IService.

```C#
public class Service : IService {}
```

If we need some more fine grained control of the services available to the container we can use manual registration through the various **Register** methods
 
## Transients

The most basic operation is resolving transient service instances. This means that we get a new instance of the implementing type each time a service type is requested.
### Example

```C#
var container = new ServiceContainer();
var instance = container.GetInstance<IService>();
var anotherInstance = container.GetInstance<IService>();
```
