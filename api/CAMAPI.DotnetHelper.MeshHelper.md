# <a id="CAMAPI_DotnetHelper_MeshHelper"></a> Class MeshHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)

```csharp
public static class MeshHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MeshHelper](CAMAPI.DotnetHelper.MeshHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MeshHelper_GetTriangle_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMesh__System_Int32_"></a> GetTriangle\(ComWrapper<ICamApiMesh\>, int\)

Get triangle by index

```csharp
public static TST3IPoint GetTriangle(this ComWrapper<ICamApiMesh> meshCom, int i)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

Mesh

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Triangle index

#### Returns

 [TST3IPoint](STTypes.TST3IPoint.md)

### <a id="CAMAPI_DotnetHelper_MeshHelper_GetTriangleCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMesh__"></a> GetTriangleCount\(ComWrapper<ICamApiMesh\>\)

Get total triangle count in the mesh

```csharp
public static int GetTriangleCount(this ComWrapper<ICamApiMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

Mesh

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshHelper_GetTriangleNormal_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMesh__System_Int32_"></a> GetTriangleNormal\(ComWrapper<ICamApiMesh\>, int\)

Get normal vector of triangle by index

```csharp
public static TST3DPoint GetTriangleNormal(this ComWrapper<ICamApiMesh> meshCom, int i)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

Mesh

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Triangle index

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MeshHelper_GetVertex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMesh__System_Int32_"></a> GetVertex\(ComWrapper<ICamApiMesh\>, int\)

Get vertex by index

```csharp
public static TST3DPoint GetVertex(this ComWrapper<ICamApiMesh> meshCom, int i)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

Mesh

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Vertex index

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_DotnetHelper_MeshHelper_GetVertexCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMesh__"></a> GetVertexCount\(ComWrapper<ICamApiMesh\>\)

Get total vertex count in the mesh

```csharp
public static int GetVertexCount(this ComWrapper<ICamApiMesh> meshCom)
```

#### Parameters

`meshCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

Mesh

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

