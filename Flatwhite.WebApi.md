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

###Decorate your action method with OutputCache attribute:

The server will response HttpStatusCode 304 by the eTag sent by browser immediately when it sees the cache is available without creating controllers, descriptors, etc which could slow down the performance.

```C#
[HttpGet]
[Route("api/vary-by-param/{packageId}")]
[OutputCache(MaxAge = 10, StaleWhileRevalidate = 5, VaryByParam = "packageId")]
public virtual async Task<HttpResponseMessage> VaryByParam(string packageId)
{
	var sw = Stopwatch.StartNew();
	var content = await new WebClient().DownloadStringTaskAsync(new Uri($"https://www.nuget.org/packages/" + packageId));
	return new HttpResponseMessage()
	{
		Content = new StringContent($"Elapsed {sw.ElapsedMilliseconds} Milliseconds", Encoding.UTF8,"text/html")
	};
}

[HttpGet]
[Route("api/vary-by-header")]
[OutputCache(MaxAge = 10, StaleWhileRevalidate = 5, VaryByHeader = "UserAgent")]
public virtual async Task<HttpResponseMessage> VaryByCustom()
{
	var sw = Stopwatch.StartNew();
	var content = await new WebClient().DownloadStringTaskAsync(new Uri($"https://www.nuget.org/packages/Flatwhite"));
	return new HttpResponseMessage()
	{
		Content = new StringContent($"Elapsed {sw.ElapsedMilliseconds} Milliseconds", Encoding.UTF8, "text/html")
	};
}
```