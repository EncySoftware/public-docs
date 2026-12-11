# <a id="CAMAPI_DotnetHelper_ModelFormerWithLevelsHelper"></a> Class ModelFormerWithLevelsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithLevels](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithLevels.md)

```csharp
public static class ModelFormerWithLevelsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithLevelsHelper](CAMAPI.DotnetHelper.ModelFormerWithLevelsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLevelsHelper_AddLevelSelected_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithLevels__CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> AddLevelSelected\(ComWrapper<ICamApiModelFormerWithLevels\>, TModelFormerLevelType\)

```csharp
public static ComWrapper<ICamApiListModelItem> AddLevelSelected(this ComWrapper<ICamApiModelFormerWithLevels> modelFormerWithLevelsCom, TModelFormerLevelType levelType)
```

#### Parameters

`modelFormerWithLevelsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLevels](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithLevels.md)\>

`levelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiListModelItem](CAMAPI.ModelFormerTypes.ICamApiListModelItem.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLevelsHelper_AsWithLevels_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithLevels\(ComWrapper<ICamApiModelFormer\>\)

```csharp
public static ComWrapper<ICamApiModelFormerWithLevels> AsWithLevels(this ComWrapper<ICamApiModelFormer> mfCom)
```

#### Parameters

`mfCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLevels](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithLevels.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithLevelsHelper_SupportsLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithLevels__CAMAPI_ModelFormerTypes_TModelFormerLevelType_"></a> SupportsLevel\(ComWrapper<ICamApiModelFormerWithLevels\>, TModelFormerLevelType\)

```csharp
public static bool SupportsLevel(this ComWrapper<ICamApiModelFormerWithLevels> modelFormerWithLevelsCom, TModelFormerLevelType levelType)
```

#### Parameters

`modelFormerWithLevelsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithLevels](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithLevels.md)\>

`levelType` [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

