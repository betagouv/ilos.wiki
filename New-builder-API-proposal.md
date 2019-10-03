## Current syntax
*ServiceProvider.ts*
```typescript=
@serviceProvider({
  nativeextension1config: ...
  nativeextension2config: ...
  customextension3config: ...
  ...
})
export class ServiceProvider extends AbstractServiceProvider {
  extensions: [CustomExtension3];
}
```
*bootstrap.ts*
```typescript=
export const bootstrap = Bootstrap.create([
  serviceProviders: [ServiceProvider],
  transports: {
    http: CustomHttp...
    ...
  },
  ...
])
```

## Proposal
Motivations : 
* avoid verbose boilerplate
* increase control over bootstraping
* reduce basic bundle size

```typescript=
export const ServiceProvider = Builder
  .create()
  .prefix('serviceName')
  .config({
    toto: 1,
  })
  .use(new ProviderExtension([
    ...,
    ...,
    ...,
  ]))
  .use((builder) => build.bind(...).expose())
  .bind(new Config({
    ...
  }))
  .expose(Action)
  .plug(ExtAction) // .inject() ?
  .build()
```
At this point, we have a parametred service provider tagged class.
We could use transport directly (or not).

```typescript=+
    .transport(HttpTransport)
    .start(8000);
```

Or we could use this anywhere
```typescript=
Builder
  .create()
  .load(myChildrenServiceProvider)
  .build();
```

## API
### Create
`create()`: like new Builder

### Prefix
`prefix(k: string)`: set the prefix for service provider

### Config
`config({[k: string]: any}) : set the configuration

### Use
`use(extension: RegisterHookInterface)`: add extension on service provider
Maybe, we can keep extension API for this migration (with remove init/destroy hook) and then accept a builder based extension as : 
`use(extension: (builder) => builder)`

### Load
`load(serviceProvider: ServiceContainerInterface)`: add a child service provider

### Bind
`bind(function.. )`: add a container binding

### Expose
`expose(action: Newable<HandlerInterface>)`: add an action callable

### Plug/Inject
`plug(action: Newable<HandlerInterface>)`: add a remote/queue handler not callable from outside

### Build
`build():Newable<ServiceContainerInterface>`: compile this to a new ServiceProvider

### Transport
`transport(transport: Newable<TransportInterface>)`: set the transport > sugar for `bind(tranport, TransportInterfaceResolver)`

### Bootstrap
`bootstrap(...transportParams: string)`: start app

### Wrap
`wrap(Newable<HandlerInterface>)`: return a callable handler

```
let init  = app
  .create()
  .prefix('user/')
  .bind(AjvValidator)
  .bind(new MongoConnection(url))
  .build()
  .init();

let handler =  init.wrap(handler);
```