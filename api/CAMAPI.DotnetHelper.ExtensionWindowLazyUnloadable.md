# <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable"></a> Class ExtensionWindowLazyUnloadable

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Wrapper over extension, so there can be created a non-modal window and disposing is correct

```csharp
public class ExtensionWindowLazyUnloadable : IExtensionLazyUnloadable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionWindowLazyUnloadable](CAMAPI.DotnetHelper.ExtensionWindowLazyUnloadable.md)

#### Implements

[IExtensionLazyUnloadable](CAMAPI.Extensions.IExtensionLazyUnloadable.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable__ctor"></a> ExtensionWindowLazyUnloadable\(\)

```csharp
public ExtensionWindowLazyUnloadable()
```

## Properties

### <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable_CanUnload"></a> CanUnload

Allow unloading only when a window is closed

```csharp
public bool CanUnload { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable_OwnerHandle"></a> OwnerHandle

Handle of the owner window

```csharp
public long OwnerHandle { get; set; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable_SetOwnerHandle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__"></a> SetOwnerHandle\(ComWrapper<ICamApiApplication\>\)

Set the owner window handle from the main application window

```csharp
public void SetOwnerHandle(ComWrapper<ICamApiApplication> applicationCom)
```

#### Parameters

`applicationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

### <a id="CAMAPI_DotnetHelper_ExtensionWindowLazyUnloadable_ShowWindow__1_System_Func___0__System_Action_System_Action_System_Exception__"></a> ShowWindow<TWindow\>\(Func<TWindow\>, Action?, Action<Exception\>?\)

Show a WPF window in a separate STA thread

```csharp
public void ShowWindow<TWindow>(Func<TWindow> createWindow, Action? onClosed = null, Action<Exception>? onException = null) where TWindow : Window, IDisposable
```

#### Parameters

`createWindow` [Func](https://learn.microsoft.com/dotnet/api/system.func\-1)<TWindow\>

Delegate to create the window instance

`onClosed` [Action](https://learn.microsoft.com/dotnet/api/system.action)?

Delegate called when the window is closed

`onException` [Action](https://learn.microsoft.com/dotnet/api/system.action\-1)<[Exception](https://learn.microsoft.com/dotnet/api/system.exception)\>?

Delegate called if an exception occurs

#### Type Parameters

`TWindow` 

