# <a id="CAMAPI_DotnetHelper_MeshListHelper"></a> Class MeshListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMeshList](CAMAPI.MeshTypes.ICamApiMeshList.md)

```csharp
public static class MeshListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MeshListHelper](CAMAPI.DotnetHelper.MeshListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MeshListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMeshList__"></a> Count\(ComWrapper<ICamApiMeshList\>\)

Count of meshes in the list

```csharp
public static int Count(this ComWrapper<ICamApiMeshList> meshListCom)
```

#### Parameters

`meshListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshList](CAMAPI.MeshTypes.ICamApiMeshList.md)\>

Mesh list

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MeshListHelper_Mesh_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_MeshTypes_ICamApiMeshList__System_Int32_"></a> Mesh\(ComWrapper<ICamApiMeshList\>, int\)

Get mesh by index (0..Count-1)

```csharp
public static ComWrapper<ICamApiMesh> Mesh(this ComWrapper<ICamApiMeshList> meshListCom, int i)
```

#### Parameters

`meshListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshList](CAMAPI.MeshTypes.ICamApiMeshList.md)\>

Mesh list

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Mesh index

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMesh](CAMAPI.MeshTypes.ICamApiMesh.md)\>

