# <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper"></a> Class ModelFormerWithZonesHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)

```csharp
public static class ModelFormerWithZonesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithZonesHelper](CAMIPC.DotnetHelper.ModelFormerWithZonesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper_AddJobZoneSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithZones__"></a> AddJobZoneSelected\(ComWrapper<ICamIpcModelFormerWithZones\>\)

Add selected geometry as a job zone

```csharp
public static ComWrapper<ICamIpcListModelItem> AddJobZoneSelected(this ComWrapper<ICamIpcModelFormerWithZones> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper_AddRestrictedZoneSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithZones__"></a> AddRestrictedZoneSelected\(ComWrapper<ICamIpcModelFormerWithZones\>\)

Add selected geometry as a restricted zone

```csharp
public static ComWrapper<ICamIpcListModelItem> AddRestrictedZoneSelected(this ComWrapper<ICamIpcModelFormerWithZones> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper_AsWithZones_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> AsWithZones\(ComWrapper<ICamIpcModelFormer\>\)

The zones side of a model former, IsNull if the former has no zones.
The job assignment former of a machining operation has them.

```csharp
public static ComWrapper<ICamIpcModelFormerWithZones> AsWithZones(this ComWrapper<ICamIpcModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper_SupportsJobZones_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithZones__"></a> SupportsJobZones\(ComWrapper<ICamIpcModelFormerWithZones\>\)

Returns true if the model former supports job zones

```csharp
public static bool SupportsJobZones(this ComWrapper<ICamIpcModelFormerWithZones> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerWithZonesHelper_SupportsRestrictedZones_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithZones__"></a> SupportsRestrictedZones\(ComWrapper<ICamIpcModelFormerWithZones\>\)

Returns true if the model former supports restricted zones

```csharp
public static bool SupportsRestrictedZones(this ComWrapper<ICamIpcModelFormerWithZones> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithZones](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithZones.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

