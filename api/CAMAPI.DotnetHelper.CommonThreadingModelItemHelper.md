# <a id="CAMAPI_DotnetHelper_CommonThreadingModelItemHelper"></a> Class CommonThreadingModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCommonThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonThreadingModelItem.md).

```csharp
public static class CommonThreadingModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CommonThreadingModelItemHelper](CAMAPI.DotnetHelper.CommonThreadingModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CommonThreadingModelItemHelper_GetCommon_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem__"></a> GetCommon\(ComWrapper<ICamApiCommonThreadingModelItem\>\)

Common tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleCommon> GetCommon(this ComWrapper<ICamApiCommonThreadingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonThreadingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

### <a id="CAMAPI_DotnetHelper_CommonThreadingModelItemHelper_GetLeads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonThreadingModelItem__"></a> GetLeads\(ComWrapper<ICamApiCommonThreadingModelItem\>\)

Leads tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleLeads> GetLeads(this ComWrapper<ICamApiCommonThreadingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonThreadingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)\>

