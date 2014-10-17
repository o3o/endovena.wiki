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
## Register client and service as types and then resolve

```D
@UnitTest
void Register_client_and_service_as_types_and_then_resolve() {
   Container container = new Container;

   container.register!(IService, SomeService)();
   container.register!(IClient, SomeClient)();
   auto client = container.get!IClient();
   client.shouldNotBeNull;
   client
      .instanceof!SomeClient
      .shouldBeTrue;

   client.service
      .instanceof!SomeService
      .shouldBeTrue;
}
```
## Specify how to reuse resolved objects
```D
@UnitTest
void Specify_how_to_reuse_resolved_objects() {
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
}
```

## Reference
Based on [dryioc wiki](https://bitbucket.org/dadhi/dryioc/wiki/BasicRegisterAndResolve)