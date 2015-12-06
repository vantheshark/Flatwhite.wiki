You can implement a MethodFilterAttribute to add additional logics before/after calling methods

Flatwhite is inspired by WebAPI and ASP.NET MVC ActionFilterAttribute, so it works quite similar. The base filter attribute has following methods. So simply implement your filter class and do whatever you want.

```C#
public abstract class MethodFilterAttribute : Attribute
{    
    public virtual void OnMethodExecuting(MethodExecutingContext methodExecutingContext);    
    public virtual Task OnMethodExecutingAsync(MethodExecutingContext methodExecutingContext);   
    public virtual void OnMethodExecuted(MethodExecutedContext methodExecutedContext);    
    public virtual Task OnMethodExecutedAsync(MethodExecutedContext methodExecutedContext);    
}
```

If you decorate the filter on async methods, only OnMethodExecutingAsync and OnMethodExecutedAsync are called. You can override only OnMethodExecuting/OnMethodExecuted methods and use the attribute to decorate on the method, the base async method will simply wrap the sync method in a completed task.

During the filters are being executed, if the Result value is set with a not-null value to the MethodExecutingContext, the remaining filters will be ignored.