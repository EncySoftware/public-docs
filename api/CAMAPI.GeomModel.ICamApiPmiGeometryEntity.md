# <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity"></a> Interface ICamApiPmiGeometryEntity

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F1280D65-3A49-4C08-BDE4-FF4E03B9F103")]
public interface ICamApiPmiGeometryEntity
```

## Properties

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_CurveCount"></a> CurveCount

```csharp
int CurveCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_PlaneMatrix"></a> PlaneMatrix

```csharp
TST3DMatrix PlaneMatrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_Pmi"></a> Pmi

```csharp
ICamApiPmi Pmi { get; }
```

#### Property Value

 [ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_TextCount"></a> TextCount

```csharp
int TextCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_GetAssociations_CAMAPI_ResultStatus_TResultStatus__"></a> GetAssociations\(out TResultStatus\)

```csharp
ICamApiPmiAssociationList GetAssociations(out TResultStatus ret)
```

#### Parameters

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPmiAssociationList](CAMAPI.GeomModel.ICamApiPmiAssociationList.md)

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_GetCurve_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetCurve\(int, out TResultStatus\)

```csharp
ICamApiCurve GetCurve(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)

### <a id="CAMAPI_GeomModel_ICamApiPmiGeometryEntity_GetText_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetText\(int, out TResultStatus\)

```csharp
ICamApiPmiDrawnText GetText(int Index, out TResultStatus ret)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)

