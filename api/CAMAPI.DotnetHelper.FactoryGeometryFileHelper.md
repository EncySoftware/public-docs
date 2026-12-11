# <a id="CAMAPI_DotnetHelper_FactoryGeometryFileHelper"></a> Class FactoryGeometryFileHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFactoryGeometryFile](CAMAPI.Singletons.ICamApiFactoryGeometryFile.md)

```csharp
public static class FactoryGeometryFileHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FactoryGeometryFileHelper](CAMAPI.DotnetHelper.FactoryGeometryFileHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FactoryGeometryFileHelper_CreateObject_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Singletons_ICamApiFactoryGeometryFile__"></a> CreateObject\(ComWrapper<ICamApiFactoryGeometryFile\>\)

Create a new geometry file writer object.

```csharp
public static ComWrapper<ISTGeomFiler> CreateObject(this ComWrapper<ICamApiFactoryGeometryFile> factoryCom)
```

#### Parameters

`factoryCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFactoryGeometryFile](CAMAPI.Singletons.ICamApiFactoryGeometryFile.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ISTGeomFiler](STGeomApiTypes.ISTGeomFiler.md)\>

### <a id="CAMAPI_DotnetHelper_FactoryGeometryFileHelper_GetSingleton"></a> GetSingleton\(\)

Resolves the [ICamApiFactoryGeometryFile](CAMAPI.Singletons.ICamApiFactoryGeometryFile.md) singleton extension.

```csharp
public static ComWrapper<ICamApiFactoryGeometryFile> GetSingleton()
```

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFactoryGeometryFile](CAMAPI.Singletons.ICamApiFactoryGeometryFile.md)\>

