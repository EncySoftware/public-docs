# <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder"></a> Interface ICamIpcExtensionLibraryBuilder

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("95444DBD-3D1F-4448-A7DF-0A51DD39587A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcExtensionLibraryBuilder
```

## Methods

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_GetOutputFolder_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetOutputFolder\(ref TExecuteContext\)

```csharp
string GetOutputFolder(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_GetProjectPath_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetProjectPath\(ref TExecuteContext\)

```csharp
string GetProjectPath(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_Run_CAMIPC_ExecuteContext_TExecuteContext__"></a> Run\(ref TExecuteContext\)

```csharp
ICamIpcExtensionLibraryBuild Run(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcExtensionLibraryBuild](CAMIPC.ExtensionManager.ICamIpcExtensionLibraryBuild.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_SetOutputFolder_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetOutputFolder\(string, ref TExecuteContext\)

```csharp
void SetOutputFolder(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_ICamIpcExtensionLibraryBuilder_SetProjectPath_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetProjectPath\(string, ref TExecuteContext\)

```csharp
void SetProjectPath(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

