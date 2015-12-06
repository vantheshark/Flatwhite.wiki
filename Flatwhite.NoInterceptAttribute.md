Same as **NoCacheAttribute**
You can implement a MethodFilterAttribute or use OutputCacheAttribute on the class/interface level to apply filter/cache to all methods. But you can ignore that for certain methods by decorating **Flatwhite.NoInterceptAttribute** or **NoCacheAttribute** on the method you want to exclude:


```C#
[OutputCache(Duration = 2, VaryByParam = "*")]
public interface IUserService
{    
    object GetById(Guid userId);

    [NoCache]
    object GetByEmail(string email);   
	
    [NoIntercept]
    IEnumerable<object> GetRoles(Guid userId);
}
```

Only method **GetById** will be cached.

