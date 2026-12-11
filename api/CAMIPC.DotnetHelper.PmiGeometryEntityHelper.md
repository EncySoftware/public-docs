# <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper"></a> Class PmiGeometryEntityHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)

```csharp
public static class PmiGeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiGeometryEntityHelper](CAMIPC.DotnetHelper.PmiGeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_AsPmiGeometryEntity_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryEntity__"></a> AsPmiGeometryEntity\(ComWrapper<ICamIpcGeometryEntity\>\)

PMI annotation or thread of an imported model (etPmi); null wrapper when the entity is of another type

```csharp
public static ComWrapper<ICamIpcPmiGeometryEntity> AsPmiGeometryEntity(this ComWrapper<ICamIpcGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_CurveCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__"></a> CurveCount\(ComWrapper<ICamIpcPmiGeometryEntity\>\)

As ICamApiPmiGeometryEntity.CurveCount

```csharp
public static int CurveCount(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_GetAssociations_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__"></a> GetAssociations\(ComWrapper<ICamIpcPmiGeometryEntity\>\)

As ICamApiPmiGeometryEntity.GetAssociations

```csharp
public static ComWrapper<ICamIpcPmiAssociationList> GetAssociations(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)\>

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_GetCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__System_Int32_"></a> GetCurve\(ComWrapper<ICamIpcPmiGeometryEntity\>, int\)

As ICamApiPmiGeometryEntity.GetCurve

```csharp
public static ComWrapper<ICamIpcCurve> GetCurve(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom, int index)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurve](CAMIPC.CurveTypes.ICamIpcCurve.md)\>

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__System_Int32_"></a> GetText\(ComWrapper<ICamIpcPmiGeometryEntity\>, int\)

As ICamApiPmiGeometryEntity.GetText

```csharp
public static ComWrapper<ICamIpcPmiDrawnText> GetText(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom, int index)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiDrawnText](CAMIPC.GeomModel.ICamIpcPmiDrawnText.md)\>

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_PlaneMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__"></a> PlaneMatrix\(ComWrapper<ICamIpcPmiGeometryEntity\>\)

As ICamApiPmiGeometryEntity.PlaneMatrix

```csharp
public static TST3DMatrix PlaneMatrix(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_Pmi_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__"></a> Pmi\(ComWrapper<ICamIpcPmiGeometryEntity\>\)

As ICamApiPmiGeometryEntity.Pmi

```csharp
public static ComWrapper<ICamIpcPmi> Pmi(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmi](CAMIPC.Pmi.ICamIpcPmi.md)\>

### <a id="CAMIPC_DotnetHelper_PmiGeometryEntityHelper_TextCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiGeometryEntity__"></a> TextCount\(ComWrapper<ICamIpcPmiGeometryEntity\>\)

As ICamApiPmiGeometryEntity.TextCount

```csharp
public static int TextCount(this ComWrapper<ICamIpcPmiGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiGeometryEntity](CAMIPC.GeomModel.ICamIpcPmiGeometryEntity.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

