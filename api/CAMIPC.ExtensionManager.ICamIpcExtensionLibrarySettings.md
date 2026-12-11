# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings"></a> Interface ICamIpcExtensionLibrarySettings

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("B9E15F63-E7C4-4944-8038-0E5F69A52E7C")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionLibrarySettings
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_AddExtension_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddExtension\(IIpcExtensionTypeInfo, ref TExecuteContext\)

```csharp
void AddExtension(IIpcExtensionTypeInfo ExtensionTypeInfo, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeInfo` [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetDescription_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDescription\(ref TExecuteContext\)

```csharp
string GetDescription(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetExtensions_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensions\(ref TExecuteContext\)

```csharp
IIpcListExtensionTypeInfo GetExtensions(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcListExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcListExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetModulePath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetModulePath\(ref TExecuteContext\)

```csharp
string GetModulePath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetName_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetName\(ref TExecuteContext\)

```csharp
string GetName(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_GetUnloadMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetUnloadMode\(ref TExecuteContext\)

```csharp
TExtensionUnloadMode GetUnloadMode(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_LoadFromFile_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadFromFile\(string, ref TExecuteContext\)

```csharp
void LoadFromFile(string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_RemoveExtension_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> RemoveExtension\(string, ref TExecuteContext\)

```csharp
void RemoveExtension(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_SaveToFile_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SaveToFile\(string, ref TExecuteContext\)

```csharp
void SaveToFile(string FilePath, ref TExecuteContext ExecuteContext)
```

#### Parameters

`FilePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_SetDescription_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDescription\(string, ref TExecuteContext\)

```csharp
void SetDescription(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_SetModulePath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetModulePath\(string, ref TExecuteContext\)

```csharp
void SetModulePath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_SetName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetName\(string, ref TExecuteContext\)

```csharp
void SetName(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibrarySettings_SetUnloadMode_CAMAPI_Extensions_TExtensionUnloadMode_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetUnloadMode\(TExtensionUnloadMode, ref TExecuteContext\)

```csharp
void SetUnloadMode(TExtensionUnloadMode Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [TExtensionUnloadMode](CAMAPI.Extensions.TExtensionUnloadMode.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

