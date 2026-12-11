# <a id="CAMIPC_DotnetHelper_PmiAssociationHelper"></a> Class PmiAssociationHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)

```csharp
public static class PmiAssociationHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiAssociationHelper](CAMIPC.DotnetHelper.PmiAssociationHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiAssociationHelper_Node_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiAssociation__"></a> Node\(ComWrapper<ICamIpcPmiAssociation\>\)

As ICamApiPmiAssociation.Node

```csharp
public static ComWrapper<ICamIpcGeometryTreeNode> Node(this ComWrapper<ICamIpcPmiAssociation> associationCom)
```

#### Parameters

`associationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcGeometryTreeNode](CAMIPC.GeomModel.ICamIpcGeometryTreeNode.md)\>

### <a id="CAMIPC_DotnetHelper_PmiAssociationHelper_Role_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiAssociation__"></a> Role\(ComWrapper<ICamIpcPmiAssociation\>\)

As ICamApiPmiAssociation.Role

```csharp
public static TCamApiPmiAssociationRole Role(this ComWrapper<ICamIpcPmiAssociation> associationCom)
```

#### Parameters

`associationCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)\>

#### Returns

 [TCamApiPmiAssociationRole](CAMAPI.GeomModel.TCamApiPmiAssociationRole.md)

