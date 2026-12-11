# <a id="CAMAPI_DotnetHelper_CurveGeometryEntityHelper"></a> Class CurveGeometryEntityHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCurveGeometryEntity](CAMAPI.GeomModel.ICamApiCurveGeometryEntity.md)

```csharp
public static class CurveGeometryEntityHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CurveGeometryEntityHelper](CAMAPI.DotnetHelper.CurveGeometryEntityHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CurveGeometryEntityHelper_Curve_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiCurveGeometryEntity__"></a> Curve\(ComWrapper<ICamApiCurveGeometryEntity\>\)

Curve associated with this curve geometry entity

```csharp
public static ComWrapper<ICamApiCurve> Curve(this ComWrapper<ICamApiCurveGeometryEntity> curveEntityCom)
```

#### Parameters

`curveEntityCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurveGeometryEntity](CAMAPI.GeomModel.ICamApiCurveGeometryEntity.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCurve](CAMAPI.CurveTypes.ICamApiCurve.md)\>

