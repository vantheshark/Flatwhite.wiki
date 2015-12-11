Flatwhite.WebApi is an output cache library for WebApi with VaryByParam (on action method) and VaryByHeader support, facilitate usages of cache control and HTTP Cache-Control Extensions for Stale Content

###WebApi2:

In your Global.asax.cs class:

```C#
GlobalConfiguration.Configure(WebApiConfig.Register);
GlobalConfiguration.Configure(x => x.UseFlatwhiteCache());
```

###Owin Usages:

In your Startup.cs class:

```C#
public void Configuration(IAppBuilder app)
{
    var config = new HttpConfiguration();            
    WebApiConfig.Register(config);

    app.UseWebApi(config)
       .UseFlatwhiteCache(config);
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
	   .UseFlatwhiteCache(config);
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

###Check cache item status:

If you call method **UseFlatwhiteCache()** with **enableStatusController** = true, Flatwhite will register the status controller which can be accessed at /_flatwhite/store/{storeId} (default store id is 0 which is MemoryCache). Go there and you can see json objects of cache items:

```javascript
[
  {
    "_type": "WebApiCacheItem",
    "key": "fw-0-FF409F4E9F0E9FC9157F57E0F63285D1",
    "size": 159,
    "createdTime": "2015-12-09T11:50:33.0689161Z",
    "maxAge": 3,
    "staleWhileRevalidate": 5,
    "storeId": 0,
    "age": 3,
    "isStale": false,
    "checksum": "BD409EB20874647CD99A0040D84C55EC",
    "responseMediaType": "text/html",
    "responseCharSet": "utf-8",
    "staleIfError": 0,
    "autoRefresh": false
  }
]
```

Like the Core Flatwhite package, Flatwhite.WebApi can automatically refresh the cache item if you have **staleWhileRevalidate** greater than 0. The first request come to the server when the cache item started to be stale will kick off the refresh process by sending a background request to the loopback address. 

So with a OutputCache setting like below:

- max-age: 2 seconds
- staleWhileRevalidate: 5 seconds 

Given that it normally takes 1 to 2 seconds to refresh a heavy cache, most of requests (except the special request sent by the server itself to refresh the stale item) sent to server will be served cached data.

Please check out a [screen cast here](http://screencast.com/t/dXb9fncx) for more details, you would see that "age" is always below 2 as the cache item is refreshed fast enough within a few seconds.