# <a id="CAMAPI_DotnetHelper_EdgeFaceInfoListHelper"></a> Class EdgeFaceInfoListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)

```csharp
public static class EdgeFaceInfoListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeFaceInfoListHelper](CAMAPI.DotnetHelper.EdgeFaceInfoListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList__"></a> Count\(ComWrapper<ICamApiEdgeFaceInfoList\>\)

Number of edges in the list

```csharp
public static int Count(this ComWrapper<ICamApiEdgeFaceInfoList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoListHelper_GetByEdge_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdge__"></a> GetByEdge\(ComWrapper<ICamApiEdgeFaceInfoList\>, ComWrapper<ICamApiEdge\>\)

Find the info for the given edge, matched by its endpoints within the build tolerance.
Returns a wrapper of null if no edge matches.

```csharp
public static ComWrapper<ICamApiEdgeFaceInfo> GetByEdge(this ComWrapper<ICamApiEdgeFaceInfoList> listCom, ComWrapper<ICamApiEdge> edgeCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)\>

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdge](CAMAPI.SurfaceTypes.ICamApiEdge.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

### <a id="CAMAPI_DotnetHelper_EdgeFaceInfoListHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiEdgeFaceInfoList__System_Int32_"></a> Item\(ComWrapper<ICamApiEdgeFaceInfoList\>, int\)

Get edge info by index

```csharp
public static ComWrapper<ICamApiEdgeFaceInfo> Item(this ComWrapper<ICamApiEdgeFaceInfoList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfoList](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfoList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiEdgeFaceInfo](CAMAPI.SurfaceTypes.ICamApiEdgeFaceInfo.md)\>

