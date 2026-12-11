# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild"></a> Interface ICamIpcExtensionLibraryBuild

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("493CB8CA-015E-4712-ABCB-79A919047656")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionLibraryBuild
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_Cancel_CAMIPC_ExecuteContext_TExecuteContext__"></a> Cancel\(ref TExecuteContext\)

```csharp
void Cancel(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_GetDiagnostics_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDiagnostics\(ref TExecuteContext\)

```csharp
ICamIpcExtensionLibraryBuildDiagnosticList GetDiagnostics(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionLibraryBuildDiagnosticList](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnosticList.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_GetLibraryPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLibraryPath\(ref TExecuteContext\)

```csharp
string GetLibraryPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_GetSettingsPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSettingsPath\(ref TExecuteContext\)

```csharp
string GetSettingsPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_GetState_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetState\(ref TExecuteContext\)

```csharp
TExtensionLibraryBuildState GetState(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TExtensionLibraryBuildState](CAMAPI.Extensions.TExtensionLibraryBuildState.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuild_WaitFor_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> WaitFor\(int, ref TExecuteContext\)

```csharp
bool WaitFor(int Timeout, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Timeout` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

