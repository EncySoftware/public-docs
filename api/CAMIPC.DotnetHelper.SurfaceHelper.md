# <a id="CAMIPC_DotnetHelper_SurfaceHelper"></a> Class SurfaceHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcSurface](CAMIPC.SurfaceTypes.ICamIpcSurface.md)

```csharp
public static class SurfaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SurfaceHelper](CAMIPC.DotnetHelper.SurfaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SurfaceHelper_GetNurbsForm_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcSurface__"></a> GetNurbsForm\(ComWrapper<ICamIpcSurface\>\)

NURBS definition of the surface

```csharp
public static ComWrapper<ICamIpcNurbsSurface> GetNurbsForm(this ComWrapper<ICamIpcSurface> surfaceCom)
```

#### Parameters

`surfaceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSurface](CAMIPC.SurfaceTypes.ICamIpcSurface.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcNurbsSurface](CAMIPC.SurfaceTypes.ICamIpcNurbsSurface.md)\>

