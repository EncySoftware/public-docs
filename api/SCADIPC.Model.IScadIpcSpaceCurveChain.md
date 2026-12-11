# <a id="SCADIPC_Model_IScadIpcSpaceCurveChain"></a> Interface IScadIpcSpaceCurveChain

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("81F85DB3-9289-56E9-A32E-F5022AC2F8C5")]
public interface IScadIpcSpaceCurveChain
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSpaceCurveChain_AddSource_System_Int64_System_Int64_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddSource\(long, long, ref TExecuteContext\)

```csharp
void AddSource(long PlaneId, long ObjectId, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveChain_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveChain_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveChain_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveChain_GetSource_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSource\(int, ref TExecuteContext\)

```csharp
TScadApiSpaceCurveSource GetSource(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

