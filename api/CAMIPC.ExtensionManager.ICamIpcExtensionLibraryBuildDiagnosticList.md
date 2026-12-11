# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList"></a> Interface ICamIpcExtensionLibraryBuildDiagnosticList

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("97A5A6DB-4501-4CAC-AF8F-EBABB1326863")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionLibraryBuildDiagnosticList
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcExtensionLibraryBuildDiagnostic GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionLibraryBuildDiagnostic](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuildDiagnostic.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuildDiagnosticList_GetText_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetText\(ref TExecuteContext\)

```csharp
string GetText(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

