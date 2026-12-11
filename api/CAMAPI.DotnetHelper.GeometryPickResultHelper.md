# <a id="CAMAPI_DotnetHelper_GeometryPickResultHelper"></a> Class GeometryPickResultHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper for [ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md): nodes of the geometry model under the points of one
ICamApiViewPort.PickGeometryNodes call.

```csharp
public static class GeometryPickResultHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryPickResultHelper](CAMAPI.DotnetHelper.GeometryPickResultHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_GeometryPickResultHelper_NodeFullName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGeometryPickResult__System_Int32_"></a> NodeFullName\(ComWrapper<ICamApiGeometryPickResult\>, int\)

FullName of the geometry tree node under the point, an empty string when no node is drawn there.

```csharp
public static string NodeFullName(this ComWrapper<ICamApiGeometryPickResult> resultCom, int index)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_GeometryPickResultHelper_NodeFullNames_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGeometryPickResult__"></a> NodeFullNames\(ComWrapper<ICamApiGeometryPickResult\>\)

FullNames of all the points in their order, an empty string for a point without a node.

```csharp
public static string[] NodeFullNames(this ComWrapper<ICamApiGeometryPickResult> resultCom)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CAMAPI_DotnetHelper_GeometryPickResultHelper_PointCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiGeometryPickResult__"></a> PointCount\(ComWrapper<ICamApiGeometryPickResult\>\)

Number of points of the call.

```csharp
public static int PointCount(this ComWrapper<ICamApiGeometryPickResult> resultCom)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiGeometryPickResult](CAMAPI.ViewPort.ICamApiGeometryPickResult.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

