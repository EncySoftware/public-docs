# <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper"></a> Class FaceListBuilderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)

```csharp
public static class FaceListBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FaceListBuilderHelper](CAMAPI.DotnetHelper.FaceListBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_SurfaceTypes_ICamApiFace_"></a> Add\(ComWrapper<ICamApiFaceListBuilder\>, ICamApiFace\)

Add a single face to the builder

```csharp
[Obsolete("Use AddFace — it surfaces failures (e.g. nil face) via TResultStatus instead of an opaque safecall E_UNEXPECTED.")]
public static void Add(this ComWrapper<ICamApiFaceListBuilder> builderCom, ICamApiFace face)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`face` [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> Add\(ComWrapper<ICamApiFaceListBuilder\>, ComWrapper<ICamApiFace\>\)

Add a single face to the builder

```csharp
[Obsolete("Use AddFace — it surfaces failures (e.g. nil face) via TResultStatus instead of an opaque safecall E_UNEXPECTED.")]
public static void Add(this ComWrapper<ICamApiFaceListBuilder> builderCom, ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_AddFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_SurfaceTypes_ICamApiFace_"></a> AddFace\(ComWrapper<ICamApiFaceListBuilder\>, ICamApiFace\)

Add a single face to the builder. Throws a readable exception on failure
(e.g. nil face) — the error description comes from TResultStatus, not from
the opaque safecall conversion that [Add(ComWrapper\<ICamApiFaceListBuilder\>, ICamApiFace)](CAMAPI.DotnetHelper.FaceListBuilderHelper.md#CAMAPI_DotnetHelper_FaceListBuilderHelper_Add_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_SurfaceTypes_ICamApiFace_)
suffers from.

```csharp
public static void AddFace(this ComWrapper<ICamApiFaceListBuilder> builderCom, ICamApiFace face)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`face` [ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_AddFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFace__"></a> AddFace\(ComWrapper<ICamApiFaceListBuilder\>, ComWrapper<ICamApiFace\>\)

Add a single face to the builder. See [AddFace(ComWrapper\<ICamApiFaceListBuilder\>, ICamApiFace)](CAMAPI.DotnetHelper.FaceListBuilderHelper.md#CAMAPI_DotnetHelper_FaceListBuilderHelper_AddFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_SurfaceTypes_ICamApiFace_).

```csharp
public static void AddFace(this ComWrapper<ICamApiFaceListBuilder> builderCom, ComWrapper<ICamApiFace> faceCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`faceCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_AddRange_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_SurfaceTypes_ICamApiFaceList_"></a> AddRange\(ComWrapper<ICamApiFaceListBuilder\>, ICamApiFaceList\)

Copy all faces from <code class="paramref">faces</code> into this builder

```csharp
public static void AddRange(this ComWrapper<ICamApiFaceListBuilder> builderCom, ICamApiFaceList faces)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`faces` [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_AddRange_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_SurfaceTypes_ICamApiFaceList__"></a> AddRange\(ComWrapper<ICamApiFaceListBuilder\>, ComWrapper<ICamApiFaceList\>\)

Copy all faces from <code class="paramref">facesCom</code> into this builder

```csharp
public static void AddRange(this ComWrapper<ICamApiFaceListBuilder> builderCom, ComWrapper<ICamApiFaceList> facesCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`facesCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_Build_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__"></a> Build\(ComWrapper<ICamApiFaceListBuilder\>\)

Build and return an immutable snapshot of the accumulated face list
(analogous to `System.Text.StringBuilder`)

```csharp
public static ComWrapper<ICamApiFaceList> Build(this ComWrapper<ICamApiFaceListBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__"></a> Count\(ComWrapper<ICamApiFaceListBuilder\>\)

Number of faces currently in the builder

```csharp
public static int Count(this ComWrapper<ICamApiFaceListBuilder> builderCom)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_Face_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__System_Int32_"></a> Face\(ComWrapper<ICamApiFaceListBuilder\>, int\)

Get face by index

```csharp
public static ComWrapper<ICamApiFace> Face(this ComWrapper<ICamApiFaceListBuilder> builderCom, int index)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFace](CAMAPI.SurfaceTypes.ICamApiFace.md)\>

### <a id="CAMAPI_DotnetHelper_FaceListBuilderHelper_GetMesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_TechSolvers_ICamApiFaceListBuilder__System_Int32_System_Double_System_Double_System_Boolean_"></a> GetMesh\(ComWrapper<ICamApiFaceListBuilder\>, int, double, double, bool\)

Get tessellated mesh of the face at <code class="paramref">index</code>

```csharp
public static ComWrapper<ICamApiMesh> GetMesh(this ComWrapper<ICamApiFaceListBuilder> builderCom, int index, double tol, double holeCappingSize, bool fromThread)
```

#### Parameters

`builderCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceListBuilder](CAMAPI.TechSolvers.ICamApiFaceListBuilder.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`tol` [double](https://learn.microsoft.com/dotnet/api/system.double)

`holeCappingSize` [double](https://learn.microsoft.com/dotnet/api/system.double)

`fromThread` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

