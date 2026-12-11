# <a id="CAMAPI_DotnetHelper_CommonGroovingModelItemHelper"></a> Class CommonGroovingModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCommonGroovingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonGroovingModelItem.md).

```csharp
public static class CommonGroovingModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CommonGroovingModelItemHelper](CAMAPI.DotnetHelper.CommonGroovingModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CommonGroovingModelItemHelper_GetCommon_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem__"></a> GetCommon\(ComWrapper<ICamApiCommonGroovingModelItem\>\)

Common tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleCommon> GetCommon(this ComWrapper<ICamApiCommonGroovingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonGroovingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonGroovingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

### <a id="CAMAPI_DotnetHelper_CommonGroovingModelItemHelper_GetLeads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem__"></a> GetLeads\(ComWrapper<ICamApiCommonGroovingModelItem\>\)

Leads tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleLeads> GetLeads(this ComWrapper<ICamApiCommonGroovingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonGroovingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonGroovingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)\>

### <a id="CAMAPI_DotnetHelper_CommonGroovingModelItemHelper_GetOverrideFeeds_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonGroovingModelItem__"></a> GetOverrideFeeds\(ComWrapper<ICamApiCommonGroovingModelItem\>\)

Override feeds parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleOverrideFeeds> GetOverrideFeeds(this ComWrapper<ICamApiCommonGroovingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonGroovingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonGroovingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleOverrideFeeds](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleOverrideFeeds.md)\>

