# <a id="CAMAPI_DotnetHelper_TechOperationTypeIteratorHelper"></a> Class TechOperationTypeIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [ICamApiTechOperationTypeIterator](CAMAPI.Technologist.ICamApiTechOperationTypeIterator.md)

```csharp
public static class TechOperationTypeIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationTypeIteratorHelper](CAMAPI.DotnetHelper.TechOperationTypeIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_TechOperationTypeIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Technologist_ICamApiTechOperationTypeIterator__"></a> AsEnumerable\(ComWrapper<ICamApiTechOperationTypeIterator\>\)

List all tech operation types in technology

```csharp
public static IEnumerable<ComWrapper<ICamApiTechOperationType>> AsEnumerable(this ComWrapper<ICamApiTechOperationTypeIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationTypeIterator](CAMAPI.Technologist.ICamApiTechOperationTypeIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiTechOperationType](CAMAPI.Technologist.ICamApiTechOperationType.md)\>\>

