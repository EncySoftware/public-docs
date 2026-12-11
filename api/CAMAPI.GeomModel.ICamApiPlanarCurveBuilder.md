# <a id="CAMAPI_GeomModel_ICamApiPlanarCurveBuilder"></a> Interface ICamApiPlanarCurveBuilder

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7A16908D-5C47-4989-B0C7-30760A616112")]
public interface ICamApiPlanarCurveBuilder
```

## Methods

### <a id="CAMAPI_GeomModel_ICamApiPlanarCurveBuilder_AddCircle_STTypes_TST2DPoint_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> AddCircle\(TST2DPoint, bool, out TResultStatus\)

```csharp
void AddCircle(TST2DPoint Center, bool CounterClockwise, out TResultStatus ret)
```

#### Parameters

`Center` [TST2DPoint](STTypes.TST2DPoint.md)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiPlanarCurveBuilder_ArcTo_STTypes_TST2DPoint_STTypes_TST2DPoint_System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> ArcTo\(TST2DPoint, TST2DPoint, bool, out TResultStatus\)

```csharp
void ArcTo(TST2DPoint EndPoint, TST2DPoint Center, bool CounterClockwise, out TResultStatus ret)
```

#### Parameters

`EndPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`Center` [TST2DPoint](STTypes.TST2DPoint.md)

`CounterClockwise` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiPlanarCurveBuilder_Finish_CAMAPI_ResultStatus_TResultStatus__"></a> Finish\(out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode Finish(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

### <a id="CAMAPI_GeomModel_ICamApiPlanarCurveBuilder_LineTo_STTypes_TST2DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> LineTo\(TST2DPoint, out TResultStatus\)

```csharp
void LineTo(TST2DPoint EndPoint, out TResultStatus ret)
```

#### Parameters

`EndPoint` [TST2DPoint](STTypes.TST2DPoint.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

