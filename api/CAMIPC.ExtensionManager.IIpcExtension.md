# <a id="CAMIPC_ExtensionManager_IIpcExtension"></a> Interface IIpcExtension

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("75AE0F86-4D93-476B-B610-7E86F893D622")]
public interface IIpcExtension
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtension_GetInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetInfo\(ref TExecuteContext\)

```csharp
IIpcExtensionInfo GetInfo(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [IIpcExtensionInfo](CAMIPC.ExtensionManager.IIpcExtensionInfo.md)

### <a id="CAMIPC_ExtensionManager_IIpcExtension_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtension_SetInfo_CAMIPC_ExtensionManager_IIpcExtensionInfo_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetInfo\(IIpcExtensionInfo, ref TExecuteContext\)

```csharp
void SetInfo(IIpcExtensionInfo Info, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Info` [IIpcExtensionInfo](CAMIPC.ExtensionManager.IIpcExtensionInfo.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

