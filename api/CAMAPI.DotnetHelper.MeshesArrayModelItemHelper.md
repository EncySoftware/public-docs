# <a id="CAMAPI_DotnetHelper_MeshesArrayModelItemHelper"></a> Class MeshesArrayModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMeshesArrayModelItem](CAMAPI.ModelFormerTypes.ICamApiMeshesArrayModelItem.md)

```csharp
public static class MeshesArrayModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MeshesArrayModelItemHelper](CAMAPI.DotnetHelper.MeshesArrayModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MeshesArrayModelItemHelper_GetFaceList_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiMeshesArrayModelItem__STTypes_TST3DMatrix_"></a> GetFaceList\(ComWrapper<ICamApiMeshesArrayModelItem\>, TST3DMatrix\)

```csharp
public static ComWrapper<ICamApiFaceList> GetFaceList(this ComWrapper<ICamApiMeshesArrayModelItem> meshesArrayModelItemCom, TST3DMatrix lcs)
```

#### Parameters

`meshesArrayModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMeshesArrayModelItem](CAMAPI.ModelFormerTypes.ICamApiMeshesArrayModelItem.md)\>

`lcs` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)\>

