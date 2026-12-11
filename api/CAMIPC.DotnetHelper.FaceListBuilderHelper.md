# <a id="CAMIPC_DotnetHelper_FaceListBuilderHelper"></a> Class FaceListBuilderHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)

```csharp
public static class FaceListBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceListBuilderHelper](CAMIPC.DotnetHelper.FaceListBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FaceListBuilderHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFace__"></a> Add\(ComWrapper<ICamIpcFaceListBuilder\>, ComWrapper<ICamIpcFace\>\)

Append a single face to the builder

```csharp
public static void Add(this ComWrapper<ICamIpcFaceListBuilder> builderCom, ComWrapper<ICamIpcFace> faceCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFace](CAMIPC.SurfaceTypes.ICamIpcFace.md)\>

### <a id="CAMIPC_DotnetHelper_FaceListBuilderHelper_Build_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder__"></a> Build\(ComWrapper<ICamIpcFaceListBuilder\>\)

Build and return the accumulated face list

```csharp
public static ComWrapper<ICamIpcFaceList> Build(this ComWrapper<ICamIpcFaceListBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceList](CAMIPC.SurfaceTypes.ICamIpcFaceList.md)\>

### <a id="CAMIPC_DotnetHelper_FaceListBuilderHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_SurfaceTypes_ICamIpcFaceListBuilder__"></a> Count\(ComWrapper<ICamIpcFaceListBuilder\>\)

Number of faces accumulated so far

```csharp
public static int Count(this ComWrapper<ICamIpcFaceListBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFaceListBuilder](CAMIPC.SurfaceTypes.ICamIpcFaceListBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

