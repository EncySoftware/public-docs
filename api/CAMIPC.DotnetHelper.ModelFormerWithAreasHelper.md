# <a id="CAMIPC_DotnetHelper_ModelFormerWithAreasHelper"></a> Class ModelFormerWithAreasHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithAreas](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithAreas.md)

```csharp
public static class ModelFormerWithAreasHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithAreasHelper](CAMIPC.DotnetHelper.ModelFormerWithAreasHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithAreasHelper_AddAreasSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithAreas__CAMAPI_ModelFormerTypes_TModelFormerAreaMode_"></a> AddAreasSelected\(ComWrapper<ICamIpcModelFormerWithAreas\>, TModelFormerAreaMode\)

Add selected areas with the specified mode

```csharp
public static ComWrapper<ICamIpcListModelItem> AddAreasSelected(this ComWrapper<ICamIpcModelFormerWithAreas> itemCom, TModelFormerAreaMode areaMode)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithAreas](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithAreas.md)\>

`areaMode` [TModelFormerAreaMode](CAMAPI.ModelFormerTypes.TModelFormerAreaMode.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

