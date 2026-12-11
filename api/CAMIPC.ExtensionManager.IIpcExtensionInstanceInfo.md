# <a id="CAMIPC_ExtensionManager_IIpcExtensionInstanceInfo"></a> Interface IIpcExtensionInstanceInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E8B8BDE6-098C-4B92-BA98-9D26A138495D")]
public interface IIpcExtensionInstanceInfo
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInstanceInfo_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
long GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInstanceInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInstanceInfo_SetId_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetId\(long, ref TExecuteContext\)

```csharp
void SetId(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

