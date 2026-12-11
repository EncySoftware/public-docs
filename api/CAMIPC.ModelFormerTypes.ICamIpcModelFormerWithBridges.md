# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBridges"></a> Interface ICamIpcModelFormerWithBridges

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("46260618-890D-42A8-BDA0-2A73C4A83858")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithBridges
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBridges_ClearBridges_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ClearBridges\(bool, ref TExecuteContext\)

```csharp
bool ClearBridges(bool SelectedOnly, ref TExecuteContext ExecuteContext)
```

#### Parameters

`SelectedOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBridges_CreateBridgeParams"></a> CreateBridgeParams\(\)

```csharp
ICamIpcBridgeParams CreateBridgeParams()
```

#### Returns

 [ICamIpcBridgeParams](CAMIPC.ModelFormerTypes.ICamIpcBridgeParams.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBridges_GenerateBridges_CAMIPC_ModelFormerTypes_ICamIpcBridgeParams_CAMIPC_ExecuteContext_TExecuteContext__"></a> GenerateBridges\(ICamIpcBridgeParams, ref TExecuteContext\)

```csharp
bool GenerateBridges(ICamIpcBridgeParams Params, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Params` [ICamIpcBridgeParams](CAMIPC.ModelFormerTypes.ICamIpcBridgeParams.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBridges_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

