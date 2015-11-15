Flatwhite.WebApi is an output cache library for WebApi with VaryByParam (on action method) and VaryByHeader support, facilitate usages of cache control and HTTP Cache-Control Extensions for Stale Content

###Owin Usages:

In your Startup.cs class:

```C#
public void Configuration(IAppBuilder app)
{
	var config = new HttpConfiguration();	
	
	WebApiConfig.Register(config);

	app.UseWebApi(config)
	   .UseFlatwhiteCache<Startup>(config) 
	   ;
}
```
###Owin with Autofac:

In your Startup.cs class:

```C#
public void Configuration(IAppBuilder app)
{
	var config = new HttpConfiguration();
	var container = BuildAutofacContainer(config);
	
	WebApiConfig.Register(config);

	app.UseWebApi(config)
	   .UseFlatwhiteCache<Startup>(config)
	   .UseAutofacMiddleware(container)
	   ;

}

private IContainer BuildAutofacContainer(HttpConfiguration config)
{
	var builder = new ContainerBuilder().EnableFlatwhiteCache();

	// This will also be set to Global.CacheStrategyProvider in UseFlatwhiteCache method
	builder.RegisterType<WebApiCacheStrategyProvider>().As<ICacheStrategyProvider>().SingleInstance();

	// This will also be set to Global.CacheAttributeProvider in UseFlatwhiteCache method
	builder.RegisterType<WebApiCacheAttributeProvider>().As<ICacheAttributeProvider>().SingleInstance();

	// This is required by EtagHeaderHandler
	builder.RegisterType<CacheResponseBuilder>().As<ICacheResponseBuilder>().SingleInstance();

	// This is required by CachControlHeaderHandlerProvider
	builder.RegisterType<EtagHeaderHandler>().As<ICachControlHeaderHandler>().SingleInstance();
	//NOTE: Register more instance of ICachControlHeaderHandler here

	var container = builder.Build();
	config.DependencyResolver = new AutofacWebApiDependencyResolver(container);
	return container;
}
```