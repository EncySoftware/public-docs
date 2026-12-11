# <a id="CAMAPI_DotnetHelper_NCProgramOperationsFilter"></a> Class NCProgramOperationsFilter

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Iterator filter passing only the operations included in the NC program, the same way
the postprocessing window of the application does. Operations excluded from the NC program
are skipped, groups are always passed through

```csharp
public sealed class NCProgramOperationsFilter : ICamApiTechOperationIteratorFilter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[NCProgramOperationsFilter](CAMAPI.DotnetHelper.NCProgramOperationsFilter.md)

#### Implements

[ICamApiTechOperationIteratorFilter](CAMAPI.TechOperation.ICamApiTechOperationIteratorFilter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_DotnetHelper_NCProgramOperationsFilter__ctor"></a> NCProgramOperationsFilter\(\)

```csharp
public NCProgramOperationsFilter()
```

## Methods

### <a id="CAMAPI_DotnetHelper_NCProgramOperationsFilter_AllowIterateTo_CAMAPI_TechOperation_ICamApiTechOperation_"></a> AllowIterateTo\(ICamApiTechOperation\)

True when the operation goes to the NC program. Operations having no such property
are included, as they are in the application itself

```csharp
public bool AllowIterateTo(ICamApiTechOperation operation)
```

#### Parameters

`operation` [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

