# <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper"></a> Class PmiGeometryEntityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)

```csharp
public static class PmiGeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiGeometryEntityHelper](CAMAPI.DotnetHelper.PmiGeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_AsPmiGeometryEntity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> AsPmiGeometryEntity\(ComWrapper<ICAMAPIGeometryEntity\>\)

PMI annotation or thread of an imported model (etPmi); null wrapper when the entity is of another type

```csharp
public static ComWrapper<ICamApiPmiGeometryEntity> AsPmiGeometryEntity(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_CurveCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__"></a> CurveCount\(ComWrapper<ICamApiPmiGeometryEntity\>\)

Number of curves the annotation is drawn with

```csharp
public static int CurveCount(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_GetAssociations_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__"></a> GetAssociations\(ComWrapper<ICamApiPmiGeometryEntity\>\)

Geometry nodes the annotation refers to, taken from the model as it is now; the list stays as it was taken

```csharp
public static ComWrapper<ICamApiPmiAssociationList> GetAssociations(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociationList](CAMAPI.GeomModel.ICamApiPmiAssociationList.md)\>

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_GetCurve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__System_Int32_"></a> GetCurve\(ComWrapper<ICamApiPmiGeometryEntity\>, int\)

Curve the annotation is drawn with (0..CurveCount-1), in model coordinates

```csharp
public static ComWrapper<ICamApiCurve> GetCurve(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom, int index)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__System_Int32_"></a> GetText\(ComWrapper<ICamApiPmiGeometryEntity\>, int\)

Text the annotation is drawn with (0..TextCount-1)

```csharp
public static ComWrapper<ICamApiPmiDrawnText> GetText(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom, int index)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiDrawnText](CAMAPI.GeomModel.ICamApiPmiDrawnText.md)\>

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_PlaneMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__"></a> PlaneMatrix\(ComWrapper<ICamApiPmiGeometryEntity\>\)

Plane of the drawn texts and curves in model coordinates; for a thread its LCS; all zeros when the source
gives no plane

```csharp
public static TST3DMatrix PlaneMatrix(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_Pmi_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__"></a> Pmi\(ComWrapper<ICamApiPmiGeometryEntity\>\)

The annotation itself: what it is ([ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md))

```csharp
public static ComWrapper<ICamApiPmi> Pmi(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmi](CAMAPI.Pmi.ICamApiPmi.md)\>

### <a id="CAMAPI_DotnetHelper_PmiGeometryEntityHelper_TextCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiGeometryEntity__"></a> TextCount\(ComWrapper<ICamApiPmiGeometryEntity\>\)

Number of texts the annotation is drawn with

```csharp
public static int TextCount(this ComWrapper<ICamApiPmiGeometryEntity> pmiEntityCom)
```

#### Parameters

`pmiEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiGeometryEntity](CAMAPI.GeomModel.ICamApiPmiGeometryEntity.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

