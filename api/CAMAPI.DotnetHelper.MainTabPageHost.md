# <a id="CAMAPI_DotnetHelper_MainTabPageHost"></a> Class MainTabPageHost

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Page of an extension of the main_tab group: a WPF element in a child window of the window CAM gives the page
(IExtensionMainTabContext.HostWindowHandle), on an STA thread of its own. Create it in IExtensionMainTab.CreatePage
and dispose of it in IExtensionMainTab.DestroyPage. A key the page does not handle goes to CAM when it comes with
Ctrl or Alt or is a function key, so the shortcuts of CAM work while the page has the focus. Code of the page calls
CAM through ComWrapper.Invoke, which waits processing the messages of the page; the content of the page is created
while CAM waits for it, so creating it must not call CAM. The host created by the context owns
[CamApplication](CAMAPI.DotnetHelper.MainTabPageHost.md#CAMAPI_DotnetHelper_MainTabPageHost_CamApplication): the page and the extension call CAM through it and never release it

```csharp
public sealed class MainTabPageHost : IDisposable
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MainTabPageHost](CAMAPI.DotnetHelper.MainTabPageHost.md)

#### Implements

[IDisposable](https://learn.microsoft.com/dotnet/api/system.idisposable)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_CamApplication"></a> CamApplication

CAM application the page and the extension call CAM through, from any thread. The host releases it on the
thread of the page when it is disposed, after the last call of the page. Throws when the host is created
without the context

```csharp
public ComWrapper<ICamApiApplication> CamApplication { get; }
```

#### Property Value

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_Dispatcher"></a> Dispatcher

Dispatcher of the thread of the page

```csharp
public Dispatcher Dispatcher { get; }
```

#### Property Value

 Dispatcher

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_Handle"></a> Handle

Handle of the child window of the page

```csharp
public nint Handle { get; }
```

#### Property Value

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

## Methods

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_Create_System_Int64_System_Func_System_Windows_UIElement__System_String_"></a> Create\(long, Func<UIElement\>, string\)

Start the thread of the page and create the page in the window CAM gives it. The content is created on the
thread of the page. Throws when the page is not created

```csharp
public static MainTabPageHost Create(long hostWindowHandle, Func<UIElement> createContent, string threadName = "Main tab page")
```

#### Parameters

`hostWindowHandle` [long](https://learn.microsoft.com/dotnet/api/system.int64)

IExtensionMainTabContext.HostWindowHandle

`createContent` [Func](https://learn.microsoft.com/dotnet/api/system.func\-1)<UIElement\>

Creates the content of the page on the thread of the page

`threadName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Name of the thread of the page

#### Returns

 [MainTabPageHost](CAMAPI.DotnetHelper.MainTabPageHost.md)

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_Create_CAMAPI_Application_IExtensionMainTabContext_System_Func_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Application_ICamApiApplication__System_Windows_UIElement__System_String_"></a> Create\(IExtensionMainTabContext, Func<ComWrapper<ICamApiApplication\>, UIElement\>, string\)

Start the thread of the page and create the page in the window CAM gives it. The content is created on the
thread of the page and gets [CamApplication](CAMAPI.DotnetHelper.MainTabPageHost.md#CAMAPI_DotnetHelper_MainTabPageHost_CamApplication). Throws when the page is not created

```csharp
public static MainTabPageHost Create(IExtensionMainTabContext context, Func<ComWrapper<ICamApiApplication>, UIElement> createContent, string threadName = "Main tab page")
```

#### Parameters

`context` [IExtensionMainTabContext](CAMAPI.Application.IExtensionMainTabContext.md)

Context of IExtensionMainTab.CreatePage

`createContent` [Func](https://learn.microsoft.com/dotnet/api/system.func\-2)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)\>, UIElement\>

Creates the content of the page on the thread of the page

`threadName` [string](https://learn.microsoft.com/dotnet/api/system.string)

Name of the thread of the page

#### Returns

 [MainTabPageHost](CAMAPI.DotnetHelper.MainTabPageHost.md)

### <a id="CAMAPI_DotnetHelper_MainTabPageHost_Dispose"></a> Dispose\(\)

Let the thread of the page release [CamApplication](CAMAPI.DotnetHelper.MainTabPageHost.md#CAMAPI_DotnetHelper_MainTabPageHost_CamApplication), destroy the window of the page and end, after
the call the page is making to CAM now. Does not wait for it: CAM waits for the window to go away after
IExtensionMainTab.DestroyPage, serving meanwhile the calls the page makes to CAM

```csharp
public void Dispose()
```

