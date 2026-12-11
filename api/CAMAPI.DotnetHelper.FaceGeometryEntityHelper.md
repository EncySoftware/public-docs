# <a id="CAMAPI_DotnetHelper_FaceGeometryEntityHelper"></a> Class FaceGeometryEntityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFaceGeometryEntity](CAMAPI.GeomModel.ICamApiFaceGeometryEntity.md)

```csharp
public static class FaceGeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceGeometryEntityHelper](CAMAPI.DotnetHelper.FaceGeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceGeometryEntityHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiFaceGeometryEntity__"></a> Face\(ComWrapper<ICamApiFaceGeometryEntity\>\)

Face associated with this face geometry entity

```csharp
public static ComWrapper<ICamApiFace> Face(this ComWrapper<ICamApiFaceGeometryEntity> faceEntityCom)
```

#### Parameters

`faceEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceGeometryEntity](CAMAPI.GeomModel.ICamApiFaceGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

