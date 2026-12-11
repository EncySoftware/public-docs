# <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo"></a> Interface IIpcExtensionInfo

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[Guid("9B73ABF7-2D9E-4611-8EEA-41CB658AE414")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IIpcExtensionInfo
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo_GetInstanceInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInstanceInfo\(ref TExecuteContext\)

```csharp
IIpcExtensionInstanceInfo GetInstanceInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionInstanceInfo](CAMIPC.ExtensionManager.IIpcExtensionInstanceInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo_GetTypeInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeInfo\(ref TExecuteContext\)

```csharp
IIpcExtensionTypeInfo GetTypeInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo_SetInstanceInfo_CAMIPC_ExtensionManager_IIpcExtensionInstanceInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInstanceInfo\(IIpcExtensionInstanceInfo, ref TExecuteContext\)

```csharp
void SetInstanceInfo(IIpcExtensionInstanceInfo InstanceInfo, ref TExecuteContext ExecuteContext)
```

#### Parameters

`InstanceInfo` [IIpcExtensionInstanceInfo](CAMIPC.ExtensionManager.IIpcExtensionInstanceInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionInfo_SetTypeInfo_CAMIPC_ExtensionManager_IIpcExtensionTypeInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetTypeInfo\(IIpcExtensionTypeInfo, ref TExecuteContext\)

```csharp
void SetTypeInfo(IIpcExtensionTypeInfo TypeInfo, ref TExecuteContext ExecuteContext)
```

#### Parameters

`TypeInfo` [IIpcExtensionTypeInfo](CAMIPC.ExtensionManager.IIpcExtensionTypeInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

