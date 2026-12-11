# <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper"></a> Class PrimeViewModelHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

```csharp
public static class PrimeViewModelHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PrimeViewModelHelper](CAMIPC.DotnetHelper.PrimeViewModelHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_ApplicationBelongs_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__System_Int32_"></a> ApplicationBelongs\(ComWrapper<ICamIpcPrimeViewModel\>, int\)

Returns true if the application with the given PID is managed by this prime

```csharp
public static bool ApplicationBelongs(this ComWrapper<ICamIpcPrimeViewModel> primeCom, int processId)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_Close_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__"></a> Close\(ComWrapper<ICamIpcPrimeViewModel\>\)

Closes the prime process

```csharp
public static void Close(this ComWrapper<ICamIpcPrimeViewModel> primeCom)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_CloseApplication_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__System_Int32_"></a> CloseApplication\(ComWrapper<ICamIpcPrimeViewModel\>, int\)

Closes the CAM application with the given PID via the prime

```csharp
public static void CloseApplication(this ComWrapper<ICamIpcPrimeViewModel> primeCom, int processId)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_CreateApplication_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__System_String_"></a> CreateApplication\(ComWrapper<ICamIpcPrimeViewModel\>, string\)

Creates a new CAM application via the prime and returns its PID

```csharp
public static int CreateApplication(this ComWrapper<ICamIpcPrimeViewModel> primeCom, string args)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

`args` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_GetUiStateJson_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__"></a> GetUiStateJson\(ComWrapper<ICamIpcPrimeViewModel\>\)

State of the window of prime for automated tests, JSON {"currentAppId", "modalState", "headerEnabled",
"projectButtonsEnabled", "saveEnabled", "showingApp"}

```csharp
public static string GetUiStateJson(this ComWrapper<ICamIpcPrimeViewModel> primeCom)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_PressSaveMenuItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__System_String_"></a> PressSaveMenuItem\(ComWrapper<ICamIpcPrimeViewModel\>, string\)

Press the item with this caption in the menu of the Save button of prime for the current tab, as the user does.
Meant for automated tests. Throws when there is no current tab, the Save button is disabled, or the menu has no
enabled item with this caption

```csharp
public static void PressSaveMenuItem(this ComWrapper<ICamIpcPrimeViewModel> primeCom, string caption)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

`caption` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_ProcessId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__"></a> ProcessId\(ComWrapper<ICamIpcPrimeViewModel\>\)

Process ID of the prime

```csharp
public static int ProcessId(this ComWrapper<ICamIpcPrimeViewModel> primeCom)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PrimeViewModelHelper_ShowApplication_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel__System_Int32_"></a> ShowApplication\(ComWrapper<ICamIpcPrimeViewModel\>, int\)

Make the tab of the CAM with this process id current, as a click on the tab. Meant for automated tests.
Throws when the application has no tab in this prime

```csharp
public static void ShowApplication(this ComWrapper<ICamIpcPrimeViewModel> primeCom, int processId)
```

#### Parameters

`primeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)\>

`processId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

