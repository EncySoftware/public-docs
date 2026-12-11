# <a id="CAMAPI_DotnetHelper_CommonShapeThreadingModelItemHelper"></a> Class CommonShapeThreadingModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCommonShapeThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonShapeThreadingModelItem.md).

```csharp
public static class CommonShapeThreadingModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CommonShapeThreadingModelItemHelper](CAMAPI.DotnetHelper.CommonShapeThreadingModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CommonShapeThreadingModelItemHelper_GetCommon_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem__"></a> GetCommon\(ComWrapper<ICamApiCommonShapeThreadingModelItem\>\)

Common tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleCommon> GetCommon(this ComWrapper<ICamApiCommonShapeThreadingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonShapeThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonShapeThreadingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleCommon](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleCommon.md)\>

### <a id="CAMAPI_DotnetHelper_CommonShapeThreadingModelItemHelper_GetLeads_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerLatheTypes_ICamApiCommonShapeThreadingModelItem__"></a> GetLeads\(ComWrapper<ICamApiCommonShapeThreadingModelItem\>\)

Leads tab parameters. Always valid regardless of active cycle type.

```csharp
public static ComWrapper<ICamApiLatheCycleLeads> GetLeads(this ComWrapper<ICamApiCommonShapeThreadingModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCommonShapeThreadingModelItem](CAMAPI.ModelFormerLatheTypes.ICamApiCommonShapeThreadingModelItem.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLatheCycleLeads](CAMAPI.ModelFormerLatheTypes.ICamApiLatheCycleLeads.md)\>

