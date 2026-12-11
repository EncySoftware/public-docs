# <a id="CAMIPC_Application_ICamIpcMaterialRegistry"></a> Interface ICamIpcMaterialRegistry

Namespace: [CAMIPC.Application](CAMIPC.Application.md)  
Assembly: CAMIPC.Application.dll  

```csharp
[Guid("EDB27549-2A75-49CB-A302-9FD138EDE4B1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMaterialRegistry
```

## Methods

### <a id="CAMIPC_Application_ICamIpcMaterialRegistry_Find_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> Find\(string, ref TExecuteContext\)

```csharp
ICamIpcMaterialAsset Find(string AssetID, ref TExecuteContext ExecuteContext)
```

#### Parameters

`AssetID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)

### <a id="CAMIPC_Application_ICamIpcMaterialRegistry_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Application_ICamIpcMaterialRegistry_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Application_ICamIpcMaterialRegistry_GetItem_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetItem\(int, ref TExecuteContext\)

```csharp
ICamIpcMaterialAsset GetItem(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcMaterialAsset](CAMIPC.Application.ICamIpcMaterialAsset.md)

