# <a id="CAMIPC_Helper_IIpcHelper"></a> Interface IIpcHelper

Namespace: [CAMIPC.Helper](CAMIPC.Helper.md)  
Assembly: CAMIPC.Helper.dll  

```csharp
[Guid("A4FA5ED9-522A-43A1-BB62-39CDB6A513D4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcHelper
```

## Properties

### <a id="CAMIPC_Helper_IIpcHelper_Logger"></a> Logger

```csharp
IIpcLogger Logger { get; set; }
```

#### Property Value

 [IIpcLogger](CAMIPC.IpcInteraction.IIpcLogger.md)

## Methods

### <a id="CAMIPC_Helper_IIpcHelper_CreatePrime_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> CreatePrime\(string, ref TExecuteContext\)

```csharp
ICamIpcPrimeViewModel CreatePrime(string Args, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Args` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

### <a id="CAMIPC_Helper_IIpcHelper_GetPrime_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPrime\(int, ref TExecuteContext\)

```csharp
ICamIpcPrimeViewModel GetPrime(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

### <a id="CAMIPC_Helper_IIpcHelper_GetPrimeView_CAMIPC_PrimeViewModel_ICamIpcPrimeViewModel_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPrimeView\(ICamIpcPrimeViewModel, ref TExecuteContext\)

```csharp
ICamIpcPrimeView GetPrimeView(ICamIpcPrimeViewModel PrimeViewModel, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PrimeViewModel` [ICamIpcPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcPrimeViewModel.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcPrimeView](CAMIPC.PrimeView.ICamIpcPrimeView.md)

### <a id="CAMIPC_Helper_IIpcHelper_GetPrimes_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetPrimes\(ref TExecuteContext\)

```csharp
ICamIpcListPrimeViewModel GetPrimes(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcListPrimeViewModel](CAMIPC.PrimeViewModel.ICamIpcListPrimeViewModel.md)

### <a id="CAMIPC_Helper_IIpcHelper_GetRunningCamApp_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRunningCamApp\(int, ref TExecuteContext\)

```csharp
ICamIpcApplication GetRunningCamApp(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Helper_IIpcHelper_GetRunningCamAppList_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRunningCamAppList\(ref TExecuteContext\)

```csharp
ICamIpcListApplication GetRunningCamAppList(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcListApplication](CAMIPC.Application.ICamIpcListApplication.md)

### <a id="CAMIPC_Helper_IIpcHelper_KillCamApp_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> KillCamApp\(int, ref TExecuteContext\)

```csharp
void KillCamApp(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Helper_IIpcHelper_KillPrime_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> KillPrime\(int, ref TExecuteContext\)

```csharp
void KillPrime(int ProcessId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ProcessId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_Helper_IIpcHelper_RunNewConsoleApp_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RunNewConsoleApp\(string, ref TExecuteContext\)

```csharp
ICamIpcApplication RunNewConsoleApp(string Args, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Args` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Helper_IIpcHelper_RunNewWinApp_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RunNewWinApp\(string, ref TExecuteContext\)

```csharp
ICamIpcApplication RunNewWinApp(string Args, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Args` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcApplication](CAMIPC.Application.ICamIpcApplication.md)

### <a id="CAMIPC_Helper_IIpcHelper_Shutdown_CAMIPC_ExecuteContext_TExecuteContext__"></a> Shutdown\(ref TExecuteContext\)

```csharp
void Shutdown(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

