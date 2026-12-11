# <a id="SCADIPC_Model_IScadIpcBlockBuilder"></a> Interface IScadIpcBlockBuilder

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("FEA955EC-9412-5484-B39F-A5347F30881A")]
public interface IScadIpcBlockBuilder
```

## Methods

### <a id="SCADIPC_Model_IScadIpcBlockBuilder_AddObject_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddObject\(long, ref TExecuteContext\)

```csharp
void AddObject(long Id, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Id` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcBlockBuilder_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcBlockBuilder_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcBlockBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcBlockBuilder_GetObjectId_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetObjectId\(int, ref TExecuteContext\)

```csharp
long GetObjectId(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

