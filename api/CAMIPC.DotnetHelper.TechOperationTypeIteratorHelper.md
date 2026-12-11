# <a id="CAMIPC_DotnetHelper_TechOperationTypeIteratorHelper"></a> Class TechOperationTypeIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcTechOperationTypeIterator](CAMIPC.Technologist.ICamIpcTechOperationTypeIterator.md)

```csharp
public static class TechOperationTypeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationTypeIteratorHelper](CAMIPC.DotnetHelper.TechOperationTypeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TechOperationTypeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_Technologist_ICamIpcTechOperationTypeIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcTechOperationTypeIterator\>\)

List all tech operation types in technology

```csharp
public static IEnumerable<ComWrapper<ICamIpcTechOperationType>> AsEnumerable(this ComWrapper<ICamIpcTechOperationTypeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationTypeIterator](CAMIPC.Technologist.ICamIpcTechOperationTypeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationType](CAMIPC.Technologist.ICamIpcTechOperationType.md)\>\>

