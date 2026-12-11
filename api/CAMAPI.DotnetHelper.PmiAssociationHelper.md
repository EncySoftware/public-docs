# <a id="CAMAPI_DotnetHelper_PmiAssociationHelper"></a> Class PmiAssociationHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiAssociation](CAMAPI.GeomModel.ICamApiPmiAssociation.md)

```csharp
public static class PmiAssociationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiAssociationHelper](CAMAPI.DotnetHelper.PmiAssociationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiAssociationHelper_Node_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiAssociation__"></a> Node\(ComWrapper<ICamApiPmiAssociation\>\)

The geometry node: a face, an edge, a curve of the model

```csharp
public static ComWrapper<ICAMAPIGeometryTreeNode> Node(this ComWrapper<ICamApiPmiAssociation> associationCom)
```

#### Parameters

`associationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociation](CAMAPI.GeomModel.ICamApiPmiAssociation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)\>

### <a id="CAMAPI_DotnetHelper_PmiAssociationHelper_Role_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiAssociation__"></a> Role\(ComWrapper<ICamApiPmiAssociation\>\)

What the node is for the annotation

```csharp
public static TCamApiPmiAssociationRole Role(this ComWrapper<ICamApiPmiAssociation> associationCom)
```

#### Parameters

`associationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociation](CAMAPI.GeomModel.ICamApiPmiAssociation.md)\>

#### Returns

 [TCamApiPmiAssociationRole](CAMAPI.GeomModel.TCamApiPmiAssociationRole.md)

