# <a id="CAMAPI_DotnetHelper_CSGeometryEntityHelper"></a> Class CSGeometryEntityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCSGeometryEntity](CAMAPI.GeomModel.ICamApiCSGeometryEntity.md)

```csharp
public static class CSGeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CSGeometryEntityHelper](CAMAPI.DotnetHelper.CSGeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CSGeometryEntityHelper_Matrix_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiCSGeometryEntity__"></a> Matrix\(ComWrapper<ICamApiCSGeometryEntity\>\)

Matrix of coordinate system geometry entity

```csharp
public static TST3DMatrix Matrix(this ComWrapper<ICamApiCSGeometryEntity> csCom)
```

#### Parameters

`csCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCSGeometryEntity](CAMAPI.GeomModel.ICamApiCSGeometryEntity.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

