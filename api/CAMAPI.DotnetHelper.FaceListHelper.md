# <a id="CAMAPI_DotnetHelper_FaceListHelper"></a> Class FaceListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

```csharp
public static class FaceListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceListHelper](CAMAPI.DotnetHelper.FaceListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__"></a> Count\(ComWrapper<ICamApiFaceList\>\)

```csharp
public static int Count(this ComWrapper<ICamApiFaceList> faceListCom)
```

#### Parameters

`faceListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FaceListHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_Int32_"></a> Face\(ComWrapper<ICamApiFaceList\>, int\)

```csharp
public static ComWrapper<ICamApiFace> Face(this ComWrapper<ICamApiFaceList> faceListCom, int index)
```

#### Parameters

`faceListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListHelper_GetMesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__System_Int32_System_Double_System_Double_System_Boolean_"></a> GetMesh\(ComWrapper<ICamApiFaceList\>, int, double, double, bool\)

```csharp
public static ComWrapper<ICamApiMesh> GetMesh(this ComWrapper<ICamApiFaceList> faceListCom, int index, double tol, double holeCappingSize, bool fromThread)
```

#### Parameters

`faceListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeCappingSize` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fromThread` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

