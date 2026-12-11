# <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo"></a> Interface IIpcExtensionLibraryInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9AE33B71-AB3D-48DA-AB75-F00E718293C9")]
public interface IIpcExtensionLibraryInfo
```

## Properties

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_Author"></a> Author

```csharp
string Author { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_IconPath"></a> IconPath

```csharp
string IconPath { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_Tags"></a> Tags

```csharp
string Tags { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_Version"></a> Version

```csharp
string Version { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetAvailableVersions_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetAvailableVersions\(ref TExecuteContext\)

```csharp
ICamIpcExtensionVersionList GetAvailableVersions(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionVersionList](CAMIPC.ExtensionManager.ICamIpcExtensionVersionList.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetDescription_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDescription\(ref TExecuteContext\)

```csharp
string GetDescription(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetLoadEvents_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetLoadEvents\(ref TExecuteContext\)

```csharp
IListString GetLoadEvents(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetModulePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModulePath\(ref TExecuteContext\)

```csharp
string GetModulePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionLibraryInfo_GetUnloadMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUnloadMode\(ref TExecuteContext\)

```csharp
TExtensionUnloadMode GetUnloadMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

