# <a id="CAMIPC_DotnetHelper_TechOperationIteratorHelper"></a> Class TechOperationIteratorHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)

```csharp
public static class TechOperationIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[TechOperationIteratorHelper](CAMIPC.DotnetHelper.TechOperationIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_TechOperationIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationIterator__"></a> AsEnumerable\(ComWrapper<ICamIpcTechOperationIterator\>\)

List all tech operations in technology

```csharp
public static IEnumerable<ComWrapper<ICamIpcTechOperation>> AsEnumerable(this ComWrapper<ICamIpcTechOperationIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperation](CAMIPC.TechOperation.ICamIpcTechOperation.md)\>\>

### <a id="CAMIPC_DotnetHelper_TechOperationIteratorHelper_SetNCProgramOperationsFilter_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcTechOperationIterator__System_Boolean_"></a> SetNCProgramOperationsFilter\(ComWrapper<ICamIpcTechOperationIterator\>, bool\)

Iterate only over the operations included in the NC program, the same way the
postprocessing window of the application does. Pass false to iterate over every operation again

```csharp
public static void SetNCProgramOperationsFilter(this ComWrapper<ICamIpcTechOperationIterator> it, bool enabled)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcTechOperationIterator](CAMIPC.TechOperation.ICamIpcTechOperationIterator.md)\>

`enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

