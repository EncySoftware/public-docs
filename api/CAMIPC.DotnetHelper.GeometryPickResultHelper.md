# <a id="CAMIPC_DotnetHelper_GeometryPickResultHelper"></a> Class GeometryPickResultHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper for [ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md): nodes of the geometry model under the points of one
ICamIpcViewPort.PickGeometryNodes call. The names came whole in that call: reading them does not go to the
application.

```csharp
public static class GeometryPickResultHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryPickResultHelper](CAMIPC.DotnetHelper.GeometryPickResultHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_GeometryPickResultHelper_NodeFullName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcGeometryPickResult__System_Int32_"></a> NodeFullName\(ComWrapper<ICamIpcGeometryPickResult\>, int\)

FullName of the geometry tree node under the point, an empty string when no node is drawn there.

```csharp
public static string NodeFullName(this ComWrapper<ICamIpcGeometryPickResult> resultCom, int index)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_GeometryPickResultHelper_NodeFullNames_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcGeometryPickResult__"></a> NodeFullNames\(ComWrapper<ICamIpcGeometryPickResult\>\)

FullNames of all the points in their order, an empty string for a point without a node.

```csharp
public static string[] NodeFullNames(this ComWrapper<ICamIpcGeometryPickResult> resultCom)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)\[\]

### <a id="CAMIPC_DotnetHelper_GeometryPickResultHelper_PointCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ViewPort_ICamIpcGeometryPickResult__"></a> PointCount\(ComWrapper<ICamIpcGeometryPickResult\>\)

Number of points of the call.

```csharp
public static int PointCount(this ComWrapper<ICamIpcGeometryPickResult> resultCom)
```

#### Parameters

`resultCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryPickResult](CAMIPC.ViewPort.ICamIpcGeometryPickResult.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

