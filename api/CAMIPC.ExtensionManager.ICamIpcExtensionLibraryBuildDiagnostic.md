# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic"></a> Interface ICamIpcExtensionLibraryBuildDiagnostic

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A4F70A2C-A3A2-4D84-A0AB-28054826A9A4")]
public interface ICamIpcExtensionLibraryBuildDiagnostic
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetCode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCode\(ref TExecuteContext\)

```csharp
string GetCode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetColumn_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetColumn\(ref TExecuteContext\)

```csharp
int GetColumn(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetDescription_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDescription\(ref TExecuteContext\)

```csharp
string GetDescription(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetFilePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFilePath\(ref TExecuteContext\)

```csharp
string GetFilePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetLine_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLine\(ref TExecuteContext\)

```csharp
int GetLine(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnostic_GetSeverity_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSeverity\(ref TExecuteContext\)

```csharp
TExtensionLibraryBuildDiagnosticSeverity GetSeverity(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TExtensionLibraryBuildDiagnosticSeverity](CAMAPI.Extensions.TExtensionLibraryBuildDiagnosticSeverity.md)

