# <a id="CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder"></a> Interface ICamIpcSpatialCurveBuilder

Namespace: [CAMIPC.GeomModel](CAMIPC.GeomModel.md)  
Assembly: CAMIPC.GeomModel.dll  

```csharp
[Guid("ABAD6AE5-A174-4D81-A870-260F0994A1E6")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcSpatialCurveBuilder
```

## Methods

### <a id="CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder_AddKnot_STTypes_TST3DPoint_CAMIPC_ExecuteContext_TExecuteContext__"></a> AddKnot\(TST3DPoint, ref TExecuteContext\)

```csharp
void AddKnot(TST3DPoint P, ref TExecuteContext ExecuteContext)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder_Finish_CAMIPC_ExecuteContext_TExecuteContext__"></a> Finish\(ref TExecuteContext\)

```csharp
ICamIpcGeometryTreeNode Finish(ref TExecuteContext ExecuteContext)
```

#### Parameters

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)

### <a id="CAMIPC_GeomModel_ICamIpcSpatialCurveBuilder_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

