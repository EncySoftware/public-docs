# <a id="CAMAPI_DotnetHelper_WindowHelper"></a> Class WindowHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper for showing WPF windows in a separate STA thread

```csharp
public static class WindowHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[WindowHelper](CAMAPI.DotnetHelper.WindowHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_WindowHelper_ShowStaWindow__1_System_Int64_System_Func___0__System_Action_System_Action_System_Exception__"></a> ShowStaWindow<TWindow\>\(long, Func<TWindow\>, Action?, Action<Exception\>?\)

Show a WPF window in a separate STA thread

```csharp
public static void ShowStaWindow<TWindow>(long ownerHandle, Func<TWindow> createWindow, Action? onClosed = null, Action<Exception>? onException = null) where TWindow : Window, IDisposable
```

#### Parameters

`ownerHandle` [long](https://learn.microsoft.com/dotnet/api/system.int64)

Handle of the owner window

`createWindow` [Func](https://learn.microsoft.com/dotnet/api/system.func\-1)<TWindow\>

Delegate to create the window instance

`onClosed` [Action](https://learn.microsoft.com/dotnet/api/system.action)?

Delegate called when the window is closed

`onException` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[Exception](https://learn.microsoft.com/dotnet/api/system.exception)\>?

Delegate called if an exception occurs

#### Type Parameters

`TWindow` 

