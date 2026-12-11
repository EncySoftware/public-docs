# <a id="SCADAPI_DotnetHelper_GeometryTreeNodeScadExtensions"></a> Class GeometryTreeNodeScadExtensions

Namespace: [SCADAPI.DotnetHelper](SCADAPI.DotnetHelper.md)  
Assembly: SCADAPI.DotnetHelper.dll  

In-process SCAD editing. Call synchronously on the application main thread.
Dispose every returned [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md). Reacquire objects after project reload.

```csharp
public static class GeometryTreeNodeScadExtensions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[GeometryTreeNodeScadExtensions](SCADAPI.DotnetHelper.GeometryTreeNodeScadExtensions.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="SCADAPI_DotnetHelper_GeometryTreeNodeScadExtensions_AsScadModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__"></a> AsScadModel\(ComWrapper<ICAMAPIGeometryTreeNode\>\)

Resolve an existing drawing. Non-SCAD nodes return a null wrapper.

```csharp
public static ComWrapper<IScadApiModel> AsScadModel(this ComWrapper<ICAMAPIGeometryTreeNode> node)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

### <a id="SCADAPI_DotnetHelper_GeometryTreeNodeScadExtensions_TryAsScadModel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode__CAMAPI_ResultStatus_TResultStatus__"></a> TryAsScadModel\(ComWrapper<ICAMAPIGeometryTreeNode\>, out TResultStatus\)

Resolve a drawing through the geometry node, returning API errors in status.

```csharp
public static ComWrapper<IScadApiModel> TryAsScadModel(this ComWrapper<ICAMAPIGeometryTreeNode> node, out TResultStatus status)
```

#### Parameters

`node` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IScadApiModel](SCADAPI.Model.IScadApiModel.md)\>

