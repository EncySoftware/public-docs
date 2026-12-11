# <a id="CAMAPI_DotnetHelper_GeometryEntityHelper"></a> Class GeometryEntityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)

```csharp
public static class GeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryEntityHelper](CAMAPI.DotnetHelper.GeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> Color\(ComWrapper<ICAMAPIGeometryEntity\>\)

Color of geometry entity

```csharp
public static int Color(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_EntityClass_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> EntityClass\(ComWrapper<ICAMAPIGeometryEntity\>\)

Class name of geometry entity

```csharp
public static string EntityClass(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_EntityType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> EntityType\(ComWrapper<ICAMAPIGeometryEntity\>\)

Type of geometry entity

```csharp
public static TCAMAPIGeometryEntityType EntityType(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [TCAMAPIGeometryEntityType](CAMAPI.GeomModel.TCAMAPIGeometryEntityType.md)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_GetBoundBox_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__STTypes_TST3DMatrix_"></a> GetBoundBox\(ComWrapper<ICAMAPIGeometryEntity\>, TST3DMatrix\)

Get bound box of geometry entity

```csharp
public static TST3DBox GetBoundBox(this ComWrapper<ICAMAPIGeometryEntity> geomCom, TST3DMatrix lcs)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

Geometry entity

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

Local coordinate system

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_ParentColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> ParentColor\(ComWrapper<ICAMAPIGeometryEntity\>\)

Whether the entity inherits its color from the parent group (true = Color returns the parent's color).

```csharp
public static bool ParentColor(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__System_Int32_"></a> SetColor\(ComWrapper<ICAMAPIGeometryEntity\>, int\)

Set color of geometry entity

```csharp
public static void SetColor(this ComWrapper<ICAMAPIGeometryEntity> geomCom, int value)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_SetParentColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__System_Boolean_"></a> SetParentColor\(ComWrapper<ICAMAPIGeometryEntity\>, bool\)

Set whether the entity inherits its color from the parent group (true = use the parent's color).

```csharp
public static void SetParentColor(this ComWrapper<ICAMAPIGeometryEntity> geomCom, bool value)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_GeometryEntityHelper_UpdateStamp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryEntity__"></a> UpdateStamp\(ComWrapper<ICAMAPIGeometryEntity\>\)

Update stamp of geometry entity

```csharp
public static long UpdateStamp(this ComWrapper<ICAMAPIGeometryEntity> geomCom)
```

#### Parameters

`geomCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryEntity](CAMAPI.GeomModel.ICAMAPIGeometryEntity.md)\>

#### Returns

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

