# <a id="CAMIPC_DotnetHelper_GeometryEntityHelper"></a> Class GeometryEntityHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)

```csharp
public static class GeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryEntityHelper](CAMIPC.DotnetHelper.GeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryEntityHelper_EntityType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryEntity__"></a> EntityType\(ComWrapper<ICamIpcGeometryEntity\>\)

Type of the geometry entity

```csharp
public static TCAMAPIGeometryEntityType EntityType(this ComWrapper<ICamIpcGeometryEntity> entityCom)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)\>

#### Returns

 [TCAMAPIGeometryEntityType](CAMAPI.GeomModel.TCAMAPIGeometryEntityType.md)

### <a id="CAMIPC_DotnetHelper_GeometryEntityHelper_GetBoundBox_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcGeometryEntity__STTypes_TST3DMatrix_"></a> GetBoundBox\(ComWrapper<ICamIpcGeometryEntity\>, TST3DMatrix\)

Bound box of the geometry entity in the <code class="paramref">lcs</code> coordinate system

```csharp
public static TST3DBox GetBoundBox(this ComWrapper<ICamIpcGeometryEntity> entityCom, TST3DMatrix lcs)
```

#### Parameters

`entityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryEntity](CAMIPC.GeomModel.ICamIpcGeometryEntity.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [TST3DBox](STTypes.TST3DBox.md)

