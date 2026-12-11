# <a id="CAMIPC_DotnetHelper_FaceListHelper"></a> Class FaceListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)

```csharp
public static class FaceListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceListHelper](CAMIPC.DotnetHelper.FaceListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FaceListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceList__"></a> Count\(ComWrapper<ICamIpcFaceList\>\)

Number of faces in the list

```csharp
public static int Count(this ComWrapper<ICamIpcFaceList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FaceListHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceList__System_Int32_"></a> Face\(ComWrapper<ICamIpcFaceList\>, int\)

Get face by index

```csharp
public static ComWrapper<ICamIpcFace> Face(this ComWrapper<ICamIpcFaceList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

