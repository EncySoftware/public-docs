# <a id="CAMIPC_DotnetHelper_ModelFormerWithLevelsHelper"></a> Class ModelFormerWithLevelsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormerWithLevels](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithLevels.md)

```csharp
public static class ModelFormerWithLevelsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithLevelsHelper](CAMIPC.DotnetHelper.ModelFormerWithLevelsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerWithLevelsHelper_AddLevelSelected_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels__CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> AddLevelSelected\(ComWrapper<ICamIpcModelFormerWithLevels\>, TModelFormerLevelType\)

Add selected geometry as a level of the given type

```csharp
public static ComWrapper<ICamIpcListModelItem> AddLevelSelected(this ComWrapper<ICamIpcModelFormerWithLevels> com, TModelFormerLevelType levelType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithLevels](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithLevels.md)\>

`levelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerWithLevelsHelper_SupportsLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithLevels__CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> SupportsLevel\(ComWrapper<ICamIpcModelFormerWithLevels\>, TModelFormerLevelType\)

Returns true if the model former supports the given level type

```csharp
public static bool SupportsLevel(this ComWrapper<ICamIpcModelFormerWithLevels> com, TModelFormerLevelType levelType)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormerWithLevels](CAMIPC.ModelFormerTypes.ICamIpcModelFormerWithLevels.md)\>

`levelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

