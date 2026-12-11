# <a id="CAMIPC_DotnetHelper_ModelFormerWithBaseSurfaceHelper"></a> Class ModelFormerWithBaseSurfaceHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithBaseSurface](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBaseSurface.md)

```csharp
public static class ModelFormerWithBaseSurfaceHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithBaseSurfaceHelper](CAMIPC.DotnetHelper.ModelFormerWithBaseSurfaceHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithBaseSurfaceHelper_GetBaseSurface_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithBaseSurface__"></a> GetBaseSurface\(ComWrapper<ICamIpcModelFormerWithBaseSurface\>\)

Returns the base surface configuration (singleton, always non-null).

```csharp
public static ComWrapper<ICamIpcBaseSurface> GetBaseSurface(this ComWrapper<ICamIpcModelFormerWithBaseSurface> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithBaseSurface](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithBaseSurface.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcBaseSurface](CAMIPC.ModelFormerTypes.ICamIpcBaseSurface.md)\>

