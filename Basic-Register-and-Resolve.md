Given sample client and service types:

```D
interface IService { }
class SomeService: IService { }

interface IClient {
   @property IService service();
}

class SomeClient : IClient {
   public this(IService service) {
      _service = service;
   }
   private IService _service;
   @property IService service() { return _service; }
}
```
## Register as types
You can register using `register!(I,C)`:

```D
Container container = new Container;
container.register!(IService, SomeService)();
container.register!(IClient, SomeClient)();

auto client = container.get!IClient();
client.shouldNotBeNull;

client.instanceof!SomeClient.shouldBeTrue;

client.service.instanceof!SomeService.shouldBeTrue;
```

## Register with  factory delegate 
```D
Container container = new Container;
container.register!IClient(c => new SomeClient(c.get!IService()));
container.register!(IService, Singleton)(c => new SomeService());

auto client = container.get!IClient();
client.shouldNotBeNull;

client
   .instanceof!SomeClient
   .shouldBeTrue;

client.service
   .instanceof!SomeService
   .shouldBeTrue;

IService s1 = container.get!IService;
IService s2 = container.get!IService;
s1.shouldEqual(s2);
```

## Specify how to reuse resolved objects
```D
Container container = new Container();

/*
 *Transient reuse means no reuse at all.
 *Every time client is resolved/injected a new object will be created.
 */
container.register!(IClient, SomeClient, Transient)();

/*
 * You can omit reuse parameter when registering Transient objects.
 *container.register!(IClient, SomeClient, Reuse.Transient)();
 */

/*
 *Singleton means that service object will be created at first resolve/injection,
 *then the same instance will be returned for all subsequent resolves from this container.
 */
container.register!(IService, SomeService, Singleton)();

auto client = container.get!(IClient);
auto anotherClient = container.get!(IClient);

assert(client !is anotherClient);
assert(client.service is anotherClient.service);
```

## Reference
Based on [dryioc wiki](https://bitbucket.org/dadhi/dryioc/wiki/BasicRegisterAndResolve)
