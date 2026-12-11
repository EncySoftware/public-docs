# <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder"></a> Interface ICamIpcPlanarCurveBuilder

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("410A425A-F978-4148-A543-E4A6D6B1B5F0")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPlanarCurveBuilder
```

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder_AddCircle_STTypes_TST2DPoint_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddCircle\(TST2DPoint, bool, ref TExecuteContext\)

```csharp
void AddCircle(TST2DPoint Center, bool CounterClockwise, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Center` [TST2DPoint](STTypes.TST2DPoint.md)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder_ArcTo_STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_CAMIPC_ExecuteContext_TExecuteContext__"></a> ArcTo\(TST2DPoint, TST2DPoint, bool, ref TExecuteContext\)

```csharp
void ArcTo(TST2DPoint EndPoint, TST2DPoint Center, bool CounterClockwise, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EndPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`Center` [TST2DPoint](STTypes.TST2DPoint.md)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder_Finish_CAMIPC_ExecuteContext_TExecuteContext__"></a> Finish\(ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode Finish(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_GeomModel_ICamIpcPlanarCurveBuilder_LineTo_STTypes_TST2DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> LineTo\(TST2DPoint, ref TExecuteContext\)

```csharp
void LineTo(TST2DPoint EndPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`EndPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

