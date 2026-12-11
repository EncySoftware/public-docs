# <a id="CAMAPI_DotnetHelper_MeshBuilderHelper"></a> Class MeshBuilderHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md).

```csharp
public static class MeshBuilderHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MeshBuilderHelper](CAMAPI.DotnetHelper.MeshBuilderHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddFaceLoop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_ReadOnlySpan_System_Double__"></a> AddFaceLoop\(ComWrapper<ICamApiMeshBuilder\>, ReadOnlySpan<double\>\)

Add a whole planar-face contour loop in one call (X,Y,Z per point), the bulk
alternative to BeginFaceLoop + per-point AddLoopPoint + EndFaceLoop. Wrap the
loops of one face between BeginFace and EndFace.

```csharp
public static void AddFaceLoop(this ComWrapper<ICamApiMeshBuilder> com, ReadOnlySpan<double> coords)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`coords` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddLoopPoint_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__STTypes_TST3DPoint_"></a> AddLoopPoint\(ComWrapper<ICamApiMeshBuilder\>, TST3DPoint\)

Add a point to the current face loop.

```csharp
public static void AddLoopPoint(this ComWrapper<ICamApiMeshBuilder> com, TST3DPoint p)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddTriangle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_Int32_System_Int32_System_Int32_"></a> AddTriangle\(ComWrapper<ICamApiMeshBuilder\>, int, int, int\)

Add a triangle referencing vertex indices from AddVertex.

```csharp
public static void AddTriangle(this ComWrapper<ICamApiMeshBuilder> com, int i1, int i2, int i3)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`i1` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`i2` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`i3` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddTriangles_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_ReadOnlySpan_System_Int32__"></a> AddTriangles\(ComWrapper<ICamApiMeshBuilder\>, ReadOnlySpan<int\>\)

Bulk-add triangles from a flat index span (3 indices per triangle) - the fast
path for large meshes. Indices reference vertices from AddVertex/AddVertices.

```csharp
public static void AddTriangles(this ComWrapper<ICamApiMeshBuilder> com, ReadOnlySpan<int> indices)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`indices` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVertex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__STTypes_TST3DPoint_STTypes_TST3DPoint_"></a> AddVertex\(ComWrapper<ICamApiMeshBuilder\>, TST3DPoint, TST3DPoint\)

Add a vertex with its position and shading normal; returns its index.

```csharp
public static int AddVertex(this ComWrapper<ICamApiMeshBuilder> com, TST3DPoint p, TST3DPoint normal)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`normal` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVertexColored_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__STTypes_TST3DPoint_STTypes_TST3DPoint_System_Int32_"></a> AddVertexColored\(ComWrapper<ICamApiMeshBuilder\>, TST3DPoint, TST3DPoint, int\)

Add a vertex with an explicit per-vertex color ($AARRGGBB); returns its index.
The renderer interpolates the color across each triangle.

```csharp
public static int AddVertexColored(this ComWrapper<ICamApiMeshBuilder> com, TST3DPoint p, TST3DPoint normal, int color)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`normal` [TST3DPoint](STTypes.TST3DPoint.md)

`color` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVertexUV_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__STTypes_TST3DPoint_STTypes_TST3DPoint_System_Double_System_Double_"></a> AddVertexUV\(ComWrapper<ICamApiMeshBuilder\>, TST3DPoint, TST3DPoint, double, double\)

Add a vertex with a texture coordinate (u, v in 0..1, origin at the image's
lower-left); returns its index. Used when the visual object carries a texture
([SetTextureFromFile(ComWrapper\<ICamApiTexturedVO\>, string)](CAMAPI.DotnetHelper.VisualObjectHelper.md#CAMAPI_DotnetHelper_VisualObjectHelper_SetTextureFromFile_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiTexturedVO__System_String_)).

```csharp
public static int AddVertexUV(this ComWrapper<ICamApiMeshBuilder> com, TST3DPoint p, TST3DPoint normal, double u, double v)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`p` [TST3DPoint](STTypes.TST3DPoint.md)

`normal` [TST3DPoint](STTypes.TST3DPoint.md)

`u` [double](https://learn.microsoft.com/dotnet/api/system.double)

`v` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVertices_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_ReadOnlySpan_System_Double__System_ReadOnlySpan_System_Double__"></a> AddVertices\(ComWrapper<ICamApiMeshBuilder\>, ReadOnlySpan<double\>, ReadOnlySpan<double\>\)

Bulk-add vertices from flat spans - the fast path for large meshes (one
interop call instead of one per vertex). Coords is X,Y,Z per vertex; normals
is the same layout or empty for a default up-normal. The spans are pinned for
the duration of the call; the kernel copies the data.

```csharp
public static void AddVertices(this ComWrapper<ICamApiMeshBuilder> com, ReadOnlySpan<double> coords, ReadOnlySpan<double> normals = default)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`coords` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`normals` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVerticesColored_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_ReadOnlySpan_System_Double__System_ReadOnlySpan_System_Double__System_ReadOnlySpan_System_Int32__"></a> AddVerticesColored\(ComWrapper<ICamApiMeshBuilder\>, ReadOnlySpan<double\>, ReadOnlySpan<double\>, ReadOnlySpan<int\>\)

Bulk per-vertex-colored variant of AddVertices. coords/normals as in
AddVertices; colors is one packed $AARRGGBB per vertex (length = coords.Length / 3).
The spans are pinned for the duration of the call; the kernel copies the data.

```csharp
public static void AddVerticesColored(this ComWrapper<ICamApiMeshBuilder> com, ReadOnlySpan<double> coords, ReadOnlySpan<double> normals, ReadOnlySpan<int> colors)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`coords` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`normals` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`colors` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_AddVerticesUV_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__System_ReadOnlySpan_System_Double__System_ReadOnlySpan_System_Double__System_ReadOnlySpan_System_Double__"></a> AddVerticesUV\(ComWrapper<ICamApiMeshBuilder\>, ReadOnlySpan<double\>, ReadOnlySpan<double\>, ReadOnlySpan<double\>\)

Bulk UV variant of AddVertices. coords/normals as in AddVertices; uvs is one
U,V pair per vertex (length = coords.Length / 3 * 2). The spans are pinned for
the duration of the call; the kernel copies the data.

```csharp
public static void AddVerticesUV(this ComWrapper<ICamApiMeshBuilder> com, ReadOnlySpan<double> coords, ReadOnlySpan<double> normals, ReadOnlySpan<double> uvs)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

`coords` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`normals` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

`uvs` [ReadOnlySpan](https://learn.microsoft.com/dotnet/api/system.readonlyspan\-1)<[double](https://learn.microsoft.com/dotnet/api/system.double)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_BeginFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> BeginFace\(ComWrapper<ICamApiMeshBuilder\>\)

Begin a planar face defined by loops.

```csharp
public static void BeginFace(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_BeginFaceLoop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> BeginFaceLoop\(ComWrapper<ICamApiMeshBuilder\>\)

Begin a loop of the current face (first = outer boundary, rest = holes).

```csharp
public static void BeginFaceLoop(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> Clear\(ComWrapper<ICamApiMeshBuilder\>\)

Drop all accumulated geometry so the builder can be reused.

```csharp
public static void Clear(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_EndFace_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> EndFace\(ComWrapper<ICamApiMeshBuilder\>\)

Triangulate the accumulated face and append it.

```csharp
public static void EndFace(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_EndFaceLoop_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> EndFaceLoop\(ComWrapper<ICamApiMeshBuilder\>\)

Finish the current face loop.

```csharp
public static void EndFaceLoop(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_GetTriangleCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> GetTriangleCount\(ComWrapper<ICamApiMeshBuilder\>\)

Number of triangles added so far.

```csharp
public static int GetTriangleCount(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshBuilderHelper_GetVertexCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ViewPort_ICamApiMeshBuilder__"></a> GetVertexCount\(ComWrapper<ICamApiMeshBuilder\>\)

Number of vertices added so far.

```csharp
public static int GetVertexCount(this ComWrapper<ICamApiMeshBuilder> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

