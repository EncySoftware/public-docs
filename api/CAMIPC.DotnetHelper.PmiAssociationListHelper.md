# <a id="CAMIPC_DotnetHelper_PmiAssociationListHelper"></a> Class PmiAssociationListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)

```csharp
public static class PmiAssociationListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PmiAssociationListHelper](CAMIPC.DotnetHelper.PmiAssociationListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PmiAssociationListHelper_AssociationCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiAssociationList__"></a> AssociationCount\(ComWrapper<ICamIpcPmiAssociationList\>\)

As ICamApiPmiAssociationList.Count

```csharp
public static int AssociationCount(this ComWrapper<ICamIpcPmiAssociationList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_PmiAssociationListHelper_GetAssociation_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_GeomModel_ICamIpcPmiAssociationList__System_Int32_"></a> GetAssociation\(ComWrapper<ICamIpcPmiAssociationList\>, int\)

As ICamApiPmiAssociationList.GetAssociation

```csharp
public static ComWrapper<ICamIpcPmiAssociation> GetAssociation(this ComWrapper<ICamIpcPmiAssociationList> listCom, int index)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociationList](CAMIPC.GeomModel.ICamIpcPmiAssociationList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPmiAssociation](CAMIPC.GeomModel.ICamIpcPmiAssociation.md)\>

