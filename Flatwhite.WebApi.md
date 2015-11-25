Flatwhite.WebApi is an output cache library for WebApi with VaryByParam (on action method) and VaryByHeader support, facilitate usages of cache control and HTTP Cache-Control Extensions for Stale Content

###Owin Usages:

In your Startup.cs class:

```C#
public void Configuration(IAppBuilder app)
{
    var config = new HttpConfiguration();
    var container = BuildAutofacContainer(config);
            
    WebApiConfig.Register(config);

    app.UseWebApi(config)
        .UseFlatwhiteCache<Startup>(config)
        .UseAutofacMiddleware(container) // Up to you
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
    var builder = new ContainerBuilder().EnableFlatwhite();

    // This will also be set to Global.CacheStrategyProvider in UseFlatwhiteCache method
    builder.RegisterType<WebApiCacheStrategyProvider>().As<ICacheStrategyProvider>().SingleInstance();

    // This is required by EtagHeaderHandler and OutputCacheAttribute when it builds the response
    builder.RegisterType<CacheResponseBuilder>().As<ICacheResponseBuilder>().SingleInstance();

    // This is required by CachControlHeaderHandlerProvider
    // NOTE: Register more instances of ICachControlHeaderHandler here
    builder.RegisterType<EtagHeaderHandler>().As<ICachControlHeaderHandler>().SingleInstance();
            
            



    builder.RegisterApiControllers(Assembly.GetExecutingAssembly());
    // OPTIONAL: Register the Autofac filter provider.
    builder.RegisterWebApiFilterProvider(config);

            

    var container = builder.Build();
    config.DependencyResolver = new AutofacWebApiDependencyResolver(container);
    return container;
}
```

###Decorate your action method with OutputCache attribute:

The server will response HttpStatusCode 304 by the eTag sent by browser immediately when it sees the cache is available without creating controllers, descriptors, etc which could slow down the performance.

```C#
[HttpGet]
[Route("api/vary-by-param-async/{packageId}")]
[OutputCache(
    MaxAge = 10,
    StaleWhileRevalidate = 5,
    VaryByParam = "packageId",
    RevalidationKey = "VaryByParamMethod",
    IgnoreRevalidationRequest = true)]
public async Task<HttpResponseMessage> VaryByParamAsync(string packageId)
{
    var sw = Stopwatch.StartNew();
    var content = await new WebClient().DownloadStringTaskAsync(new Uri($"https://www.nuget.org/packages/" + packageId));
    return new HttpResponseMessage()
    {
        Content = new StringContent($"Elapsed {sw.ElapsedMilliseconds} Milliseconds", Encoding.UTF8, "text/html")
    };
}

[HttpGet]
[Route("api/vary-by-param/{packageId}")]
[OutputCache(
    MaxAge = 10, 
    StaleWhileRevalidate = 5, 
    VaryByParam = "packageId", 
    RevalidationKey = "VaryByParamMethod",
    IgnoreRevalidationRequest = true)]
public HttpResponseMessage VaryByParam(string packageId)
{
    var sw = Stopwatch.StartNew();
    var content = new WebClient().DownloadString(new Uri($"https://www.nuget.org/packages/" + packageId));
    return new HttpResponseMessage()
    {
        Content = new StringContent($"Elapsed {sw.ElapsedMilliseconds} Milliseconds", Encoding.UTF8,"text/html")
    };
}

[HttpGet]
[Route("api/vary-by-header")]
[OutputCache(
    MaxAge = 10, 
    StaleWhileRevalidate = 5, 
    VaryByHeader = "UserAgent")]
public virtual async Task<HttpResponseMessage> VaryByHeader()
{
    var sw = Stopwatch.StartNew();
    var content = await new WebClient().DownloadStringTaskAsync(new Uri($"https://www.nuget.org/packages/Flatwhite"));
    return new HttpResponseMessage()
    {
        Content = new StringContent($"Elapsed {sw.ElapsedMilliseconds} Milliseconds", Encoding.UTF8, "text/html")
    };
}


[HttpGet]
[Route("api/reset")]
[Revalidate("VaryByParamMethod")]
public virtual HttpResponseMessage ResetCache()
{
    return new HttpResponseMessage(HttpStatusCode.OK);
}
```

Like the Core Flatwhite package, Flatwhite.WebApi can automatically refresh the cache item if you have **staleWhileRevalidate** greater than 0. 
It will create instance of WebApi controller and invoke the ActionMethod with cached arguments.
Unfortunately, It will not work if the controller required QueryString, Headers or anything outside these action method parameters. But you can override the MethodInfo, Arguments or method **Phoenix.GetTargetInstance** (Sorry, I can't resist name it Phoenix ;) ), **Phoenix.GetMethodResult** or completely change the way the Phoenix reborn by overriding method "Phoenix.Reborn(object)" Idealy, keep Controller thin and use proper Model binding instead of dodgy access the Request object.

Actually, I had an idea of making it work with such controller and will implement it in near future.