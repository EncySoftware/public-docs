# <a id="CAMAPI_DotnetHelper_SurfaceHelper"></a> Class SurfaceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiSurface](CAMAPI.SurfaceTypes.ICamApiSurface.md)

```csharp
public static class SurfaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SurfaceHelper](CAMAPI.DotnetHelper.SurfaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SurfaceHelper_GetNurbsForm_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiSurface__"></a> GetNurbsForm\(ComWrapper<ICamApiSurface\>\)

NURBS definition of the surface

```csharp
public static ComWrapper<ICamApiNurbsSurface> GetNurbsForm(this ComWrapper<ICamApiSurface> surfaceCom)
```

#### Parameters

`surfaceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSurface](CAMAPI.SurfaceTypes.ICamApiSurface.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiNurbsSurface](CAMAPI.SurfaceTypes.ICamApiNurbsSurface.md)\>

