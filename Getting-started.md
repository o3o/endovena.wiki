## Dependency Injection
With endovena (or any DI framework for that matter)  you can design your application around loosely coupled components using the [dependency injection pattern](https://en.wikipedia.org/wiki/Dependency_injection).

Let's assume that we have sample classes and interfaces as below:
```
interface IService { }
class SomeService : IService { }

interface IClient {
    IService service { get; }
    void useClient();
}
class SomeClient : IClient {
    this(IService service) {
        _service = service;
    }
    private IService _service;
    @property IService service() {
       return _service;
    }
    void useClient() {
    }
}
```
The `SomeClient` class depends on the `IService` interface.

With manual way of creating objects you will usually write the following:
```
IService service = new SomeService();
IClient client = new SomeClient(service);
```

With IoC Container you will register interfaces with corresponding implementation types and then get the code generated for you.

## Introducing endovena

``` d
// Somewhere in application/component setup
import endovena;

// 1. Create a new endovena container
Container _container = new Container();

// 2. Configure the container (register)
_container.register!(IClient, SomeClient)();
_container.register!(IService, SomeService, Reuse.Singleton);
```
The given configuration registers implementations for the `IClient` and `IService` interfaces.
 In the given example, every time you ask the container for an `IClient`, it will create a new `Client` on your behalf.

``` d
// Later
var client = _container.get!IClient();
client.useClient();
```
