As it's name, it will log execution time for methods decorated with the attribute.

```c#
public interface IUserService
{
    [LogExecutionTime]
    object GetById(Guid userId);
}
```

If the method **GetById** above all another method which is also decorated with this attribute, the calling stack-trace will be printed together like

```
Namespace.IUserService.GetById: 70ms
    Namespace.IOtherService.OtherMethod: 20ms
        Namespace.IOtherService2.OtherMethod2: 20ms
```