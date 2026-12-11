# <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment"></a> Interface IScadIpcSpaceCurveSegment

Namespace: [SCADIPC.Model](SCADIPC.Model.md)  
Assembly: SCADIPC.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("541139D7-EA40-5F33-9515-159E761A26FD")]
public interface IScadIpcSpaceCurveSegment
```

## Methods

### <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment_AddNode_System_Int64_System_Int64_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddNode\(long, long, int, ref TExecuteContext\)

```csharp
void AddNode(long PlaneId, long ObjectId, int PointIndex, ref TExecuteContext ExecuteContext)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`ObjectId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`PointIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment_Clear_CAMIPC_ExecuteContext_TExecuteContext__"></a> Clear\(ref TExecuteContext\)

```csharp
void Clear(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment_GetCount_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetCount\(ref TExecuteContext\)

```csharp
int GetCount(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="SCADIPC_Model_IScadIpcSpaceCurveSegment_GetNode_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetNode\(int, ref TExecuteContext\)

```csharp
TScadApiSpaceCurveNode GetNode(int Index, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

