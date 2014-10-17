Let's assume that we have sample classes and interfaces as below:
```
interface IService { }
class SomeService : IService { }

interface IClient {
    IService Service { get; }
}
class SomeClient : IClient {
    this(IService service) {
        _service = service;
    }
    private IService _service;
    @property IService service() {
       return _service;
    }
}
```
With manual way of creating objects you will usually write the following:
```
IService service = new SomeService();
IClient client = new SomeClient(service);
```

With IoC Container you will register interfaces with corresponding implementation types and then get the code generated for you, plus IoC Container provides many more.

With endovena Container:
``` d
// Somewhere in application/component setup
import endovena;
Container _container = new Container();
_container.register!(IClient, SomeClient)();
_container.register!(IService, SomeService, Reuse.Singleton);

// Later
var client = _container.get!IClient();
client.use();
```
