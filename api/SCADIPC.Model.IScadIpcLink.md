# <a id="SCADIPC_Model_IScadIpcLink"></a> Interface IScadIpcLink

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[Guid("AED5FA7C-C9A2-516C-9B30-D9176FE8D34B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadIpcLink
```

## Methods

### <a id="SCADIPC_Model_IScadIpcLink_GetFirstId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFirstId\(ref TExecuteContext\)

```csharp
long GetFirstId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_Model_IScadIpcLink_GetFirstPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetFirstPoint\(ref TExecuteContext\)

```csharp
int GetFirstPoint(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcLink_GetId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetId\(ref TExecuteContext\)

```csharp
long GetId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_Model_IScadIpcLink_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcLink_GetKind_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetKind\(ref TExecuteContext\)

```csharp
TScadApiLinkKind GetKind(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiLinkKind](SCADAPI.Model.TScadApiLinkKind.md)

### <a id="SCADIPC_Model_IScadIpcLink_GetSecondId_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSecondId\(ref TExecuteContext\)

```csharp
long GetSecondId(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

### <a id="SCADIPC_Model_IScadIpcLink_GetSecondPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSecondPoint\(ref TExecuteContext\)

```csharp
int GetSecondPoint(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

