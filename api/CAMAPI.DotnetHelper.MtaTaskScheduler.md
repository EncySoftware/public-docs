# <a id="CAMAPI_DotnetHelper_MtaTaskScheduler"></a> Class MtaTaskScheduler

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Simple task scheduler that runs tasks on pulled threads with MTA apartment state. Automatically
cleans up resources when the application exits

```csharp
public static class MtaTaskScheduler
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MtaTaskScheduler](CAMAPI.DotnetHelper.MtaTaskScheduler.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MtaTaskScheduler_Run_System_Action_"></a> Run\(Action\)

Execute action on a pulled thread

```csharp
public static Task Run(Action action)
```

#### Parameters

`action` [Action](https://learn.microsoft.com/dotnet/api/system.action)

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task)

### <a id="CAMAPI_DotnetHelper_MtaTaskScheduler_Run__1_System_Func___0__"></a> Run<T\>\(Func<T\>\)

Delegate that returns a value

```csharp
public static Task<T> Run<T>(Func<T> func)
```

#### Parameters

`func` [Func](https://learn.microsoft.com/dotnet/api/system.func\-1)<T\>

#### Returns

 [Task](https://learn.microsoft.com/dotnet/api/system.threading.tasks.task\-1)<T\>

#### Type Parameters

`T` 

