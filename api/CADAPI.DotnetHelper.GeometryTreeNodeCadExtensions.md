# <a id="CADAPI_DotnetHelper_GeometryTreeNodeCadExtensions"></a> Class GeometryTreeNodeCadExtensions

Namespace: [CADAPI.DotnetHelper](CADAPI.DotnetHelper.md)  
Assembly: CADAPI.DotnetHelper.dll  

Bridge extensions on [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md) that resolve a
CAD-typed node into its [ICadApiModel](CADAPI.Model.ICadApiModel.md). Lives in CADAPI side
of the dependency (CADAPI references CAMAPI, not the other way around).

```csharp
public static class GeometryTreeNodeCadExtensions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeCadExtensions](CADAPI.DotnetHelper.GeometryTreeNodeCadExtensions.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CADAPI_DotnetHelper_GeometryTreeNodeCadExtensions_AsCadModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> AsCadModel\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Resolve this geometry tree node as a CAD model. The wrapper's
<code>Instance</code> is null (i.e. <code>.IsNull()</code> returns true) when the
node is not CAD-typed (e.g. group folder, mesh, body). Throws if the
resolver reports an error.

```csharp
public static ComWrapper<ICadApiModel> AsCadModel(this ComWrapper<ICAMAPIGeometryTreeNode> nodeCom)
```

#### Parameters

`nodeCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICadApiModel](CADAPI.Model.ICadApiModel.md)\>

