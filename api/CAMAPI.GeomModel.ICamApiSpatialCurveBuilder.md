# <a id="CAMAPI_GeomModel_ICamApiSpatialCurveBuilder"></a> Interface ICamApiSpatialCurveBuilder

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[Guid("DB3C8960-BDBE-4866-9F7B-2A0B639A21DA")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiSpatialCurveBuilder
```

## Methods

### <a id="CAMAPI_GeomModel_ICamApiSpatialCurveBuilder_AddKnot_STTypes_TST3DPoint_CAMAPI_ResultStatus_TResultStatus__"></a> AddKnot\(TST3DPoint, out TResultStatus\)

```csharp
void AddKnot(TST3DPoint P, out TResultStatus ret)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_GeomModel_ICamApiSpatialCurveBuilder_Finish_CAMAPI_ResultStatus_TResultStatus__"></a> Finish\(out TResultStatus\)

```csharp
ICAMAPIGeometryTreeNode Finish(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

