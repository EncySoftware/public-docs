# <a id="CAMIPC_DotnetHelper_IpcHelperHelper"></a> Class IpcHelperHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [IIpcHelper](CAMIPC.Helper.IIpcHelper.md)

```csharp
public static class IpcHelperHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IpcHelperHelper](CAMIPC.DotnetHelper.IpcHelperHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_GetPrimes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__"></a> GetPrimes\(ComWrapper<IIpcHelper\>\)

Returns the list of running prime instances. Like IIpcHelper.GetPrimes it skips a prime that is exiting
and waits for one that is starting

```csharp
public static ComWrapper<ICamIpcListPrimeViewModel> GetPrimes(this ComWrapper<IIpcHelper> helperCom)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)\>

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_GetRunningCamApp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__System_Int32_"></a> GetRunningCamApp\(ComWrapper<IIpcHelper\>, int\)

Get exising instance of CAM application

```csharp
public static ComWrapper<ICamIpcApplication> GetRunningCamApp(this ComWrapper<IIpcHelper> helperCom, int processId)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_GetRunningCamAppList_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__"></a> GetRunningCamAppList\(ComWrapper<IIpcHelper\>\)

Returns the list of running CAM applications. Like IIpcHelper.GetRunningCamAppList it does not wait:
a CAM that is starting or exiting is not listed

```csharp
public static ComWrapper<ICamIpcListApplication> GetRunningCamAppList(this ComWrapper<IIpcHelper> helperCom)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)\>

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_KillCamApp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__System_Int32_"></a> KillCamApp\(ComWrapper<IIpcHelper\>, int\)

Kill process of CAM application by ID

```csharp
public static void KillCamApp(this ComWrapper<IIpcHelper> helperCom, int processId)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_RunNewConsoleApp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__System_String_"></a> RunNewConsoleApp\(ComWrapper<IIpcHelper\>, string\)

Create new instance of CAM application in console mode

```csharp
public static ComWrapper<ICamIpcApplication> RunNewConsoleApp(this ComWrapper<IIpcHelper> helperCom, string commandLine)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

`commandLine` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_RunNewWinApp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__System_String_"></a> RunNewWinApp\(ComWrapper<IIpcHelper\>, string\)

Create prime and run inside it a new instance of CAM application in window mode

```csharp
public static ComWrapper<ICamIpcApplication> RunNewWinApp(this ComWrapper<IIpcHelper> helperCom, string commandLine)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

`commandLine` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)\>

### <a id="CAMIPC_DotnetHelper_IpcHelperHelper_Shutdown_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Helper_IIpcHelper__"></a> Shutdown\(ComWrapper<IIpcHelper\>\)

Finish the work with the helper: stop the event listeners of every helper of this DLL and wait for their threads.
Call it after the event handlers are unregistered and before the helper and its DLL are released.
Called inside an event handler, it throws: the handler's thread cannot wait for itself

```csharp
public static void Shutdown(this ComWrapper<IIpcHelper> helperCom)
```

#### Parameters

`helperCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcHelper](CAMIPC.Helper.IIpcHelper.md)\>

