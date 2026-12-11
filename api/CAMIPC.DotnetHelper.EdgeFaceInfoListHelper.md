# <a id="CAMIPC_DotnetHelper_EdgeFaceInfoListHelper"></a> Class EdgeFaceInfoListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)

```csharp
public static class EdgeFaceInfoListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[EdgeFaceInfoListHelper](CAMIPC.DotnetHelper.EdgeFaceInfoListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoListHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList__"></a> AsEnumerable\(ComWrapper<ICamIpcEdgeFaceInfoList\>\)

Enumerate all edge infos in the list

```csharp
public static IEnumerable<ComWrapper<ICamIpcEdgeFaceInfo>> AsEnumerable(this ComWrapper<ICamIpcEdgeFaceInfoList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>\>

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList__"></a> Count\(ComWrapper<ICamIpcEdgeFaceInfoList\>\)

Number of edges in the list

```csharp
public static int Count(this ComWrapper<ICamIpcEdgeFaceInfoList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoListHelper_GetByEdge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdge__"></a> GetByEdge\(ComWrapper<ICamIpcEdgeFaceInfoList\>, ComWrapper<ICamIpcEdge\>\)

Find the info for the given edge, matched by its endpoints within the build tolerance.
Returns a wrapper of null if no edge matches.

```csharp
public static ComWrapper<ICamIpcEdgeFaceInfo> GetByEdge(this ComWrapper<ICamIpcEdgeFaceInfoList> listCom, ComWrapper<ICamIpcEdge> edgeCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)\>

`edgeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdge](CAMIPC.SurfaceTypes.ICamIpcEdge.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

### <a id="CAMIPC_DotnetHelper_EdgeFaceInfoListHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcEdgeFaceInfoList__System_Int32_"></a> Item\(ComWrapper<ICamIpcEdgeFaceInfoList\>, int\)

Get edge info by index

```csharp
public static ComWrapper<ICamIpcEdgeFaceInfo> Item(this ComWrapper<ICamIpcEdgeFaceInfoList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfoList](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfoList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcEdgeFaceInfo](CAMIPC.SurfaceTypes.ICamIpcEdgeFaceInfo.md)\>

