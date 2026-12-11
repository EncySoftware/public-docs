# <a id="CAMIPC_Extension_PLM_IIpcPLMManager"></a> Interface IIpcPLMManager

Namespace: [CAMIPC.Extension.PLM](CAMIPC.Extension.PLM.md)  
Assembly: CAMIPC.Extension.PLM.dll  

```csharp
[Guid("79FBB9DE-56F4-4D71-A660-D52846E2A7FE")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcPLMManager
```

## Methods

### <a id="CAMIPC_Extension_PLM_IIpcPLMManager_FindFirstConnectionByExtensionType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> FindFirstConnectionByExtensionType\(string, ref TExecuteContext\)

```csharp
string FindFirstConnectionByExtensionType(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Extension_PLM_IIpcPLMManager_GetConnectionsByExtensionType_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetConnectionsByExtensionType\(string, ref TExecuteContext\)

```csharp
string GetConnectionsByExtensionType(string ExtensionTypeId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Extension_PLM_IIpcPLMManager_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

