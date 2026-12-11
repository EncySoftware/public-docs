# <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup"></a> Interface IIpcExtensionTypeGroup

Namespace: [CAMIPC.ExtensionManager](CAMIPC.ExtensionManager.md)  
Assembly: CAMIPC.ExtensionManager.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("AF633F3C-45AB-49DE-8A9F-85A0E5CEBD83")]
public interface IIpcExtensionTypeGroup
```

## Methods

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetCaption_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCaption\(ref TExecuteContext\)

```csharp
string GetCaption(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetDescription_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDescription\(ref TExecuteContext\)

```csharp
string GetDescription(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetExtensionIID_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetExtensionIID\(ref TExecuteContext\)

```csharp
Guid GetExtensionIID(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
string GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetIsSystem_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetIsSystem\(ref TExecuteContext\)

```csharp
bool GetIsSystem(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ExtensionManager_IIpcExtensionTypeGroup_GetTypeInfoIID_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetTypeInfoIID\(ref TExecuteContext\)

```csharp
Guid GetTypeInfoIID(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

