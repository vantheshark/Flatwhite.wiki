## Enable interceptors with Autofac
For now, you will need [![Autofac](https://img.shields.io/badge/Autofac-3.5.2-yellow.svg)](https://www.nuget.org/packages/Autofac/3.5.2) and [![Castle.Core](https://img.shields.io/badge/Castle.Core-3.3.3-yellow.svg)](https://www.nuget.org/packages/Castle.Core/3.3.3). After add these 2 nuget packages, simply call EnableInterceptors() on type registration you want to intercept:

```C#
var builder = new ContainerBuilder();
builder.RegisterModule(new FlatwhiteCoreModule());
builder.RegisterType<UserService>()	  
	.As<IUserService>()	 
	.EnableInterceptors();
```

Or you can apply for all registrations by using **FlatwhiteBuilderInterceptModule**

```C#
var builder = new ContainerBuilder();
builder.RegisterModule(new FlatwhiteCoreModule());
builder.RegisterType<BlogService>()
	.AsImplementedInterfaces()
	.AsSelf();

// Register other types normally
...

// Then register FlatwhiteBuilderInterceptModule at the END before building the Container
builder.RegisterModule<FlatwhiteBuilderInterceptModule>();            
var container = builder.Build();
```

More info about built-in attributes:

[Flatwhite.ExceptionFilterAttribute](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.ExceptionFilterAttribute)

[Flatwhite.MethodFilterAttribute](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.MethodFilterAttribute)

[Flatwhite.OutputCacheAttribute](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.OutputCacheAttribute)

[Flatwhite.RevalidateAttribute](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.RevalidateAttribute)

[Flatwhite.NoInterceptAttribute](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.NoInterceptAttribute)

## Using Flatwhite with WebAPI

[Flatwhite.WebAPI](https://github.com/vanthoainguyen/Flatwhite/wiki/Flatwhite.WebApi)
