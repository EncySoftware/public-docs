# <a id="CAMAPI_DotnetHelper_PmiAssociationListHelper"></a> Class PmiAssociationListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiPmiAssociationList](CAMAPI.GeomModel.ICamApiPmiAssociationList.md)

```csharp
public static class PmiAssociationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiAssociationListHelper](CAMAPI.DotnetHelper.PmiAssociationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PmiAssociationListHelper_AssociationCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiAssociationList__"></a> AssociationCount\(ComWrapper<ICamApiPmiAssociationList\>\)

Number of the nodes

```csharp
public static int AssociationCount(this ComWrapper<ICamApiPmiAssociationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociationList](CAMAPI.GeomModel.ICamApiPmiAssociationList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PmiAssociationListHelper_GetAssociation_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_GeomModel_ICamApiPmiAssociationList__System_Int32_"></a> GetAssociation\(ComWrapper<ICamApiPmiAssociationList\>, int\)

Geometry node with its role (0..Count-1)

```csharp
public static ComWrapper<ICamApiPmiAssociation> GetAssociation(this ComWrapper<ICamApiPmiAssociationList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociationList](CAMAPI.GeomModel.ICamApiPmiAssociationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPmiAssociation](CAMAPI.GeomModel.ICamApiPmiAssociation.md)\>

