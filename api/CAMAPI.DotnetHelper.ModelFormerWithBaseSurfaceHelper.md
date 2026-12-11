# <a id="CAMAPI_DotnetHelper_ModelFormerWithBaseSurfaceHelper"></a> Class ModelFormerWithBaseSurfaceHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithBaseSurface](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBaseSurface.md)

```csharp
public static class ModelFormerWithBaseSurfaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithBaseSurfaceHelper](CAMAPI.DotnetHelper.ModelFormerWithBaseSurfaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBaseSurfaceHelper_AsWithBaseSurface_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithBaseSurface\(ComWrapper<ICamApiModelFormer\>\)

QueryInterface on a generic [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md). Check <code>.IsNull</code>
if the former does not support a base surface (i.e. it's not a TCurveOpModelFormer
or TEngraveModelFormer descendant).

```csharp
public static ComWrapper<ICamApiModelFormerWithBaseSurface> AsWithBaseSurface(this ComWrapper<ICamApiModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBaseSurface](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBaseSurface.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBaseSurfaceHelper_GetBaseSurface_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBaseSurface__"></a> GetBaseSurface\(ComWrapper<ICamApiModelFormerWithBaseSurface\>\)

Returns the base surface configuration (singleton, always non-null).

```csharp
public static ComWrapper<ICamApiBaseSurface> GetBaseSurface(this ComWrapper<ICamApiModelFormerWithBaseSurface> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBaseSurface](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBaseSurface.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBaseSurface](CAMAPI.ModelFormerTypes.ICamApiBaseSurface.md)\>

