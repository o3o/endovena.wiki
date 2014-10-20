Edovena is capable to register and resolve service by name.
Given:
```D
class Service: IService { }
class AnotherService : IService { }
```
you can get service by name:

```D
Container container = new Container;
container.register!(IService, Service)("first");
container.register!(IService, AnotherService)("second");
auto service = container.get!IService("second");
service.instanceof!AnotherService.shouldBeTrue;
```
Given named and default registerations, get without name returns default

```D
Container container = new Container;
container.register!(IService, Service);
container.register!(IService, AnotherService)("another");
auto service = container.get!IService();
service.instanceof!Service.shouldBeTrue;
```

Given named and default registerations, Get with name should return correspondingly named service

```D
Container container = new Container;
container.register!(IService, Service);
container.register!(IService, AnotherService)("another");
auto service = container.get!IService("another");
service.instanceof!AnotherService.shouldBeTrue;
```