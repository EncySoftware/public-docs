# <a id="CAMAPI_DotnetHelper_LevelModelItemHelper"></a> Class LevelModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiLevelModelItem](CAMAPI.ModelFormerTypes.ICamApiLevelModelItem.md)

```csharp
public static class LevelModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LevelModelItemHelper](CAMAPI.DotnetHelper.LevelModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_LevelModelItemHelper_LevelType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLevelModelItem__"></a> LevelType\(ComWrapper<ICamApiLevelModelItem\>\)

```csharp
public static TModelFormerLevelType LevelType(this ComWrapper<ICamApiLevelModelItem> levelModelItemCom)
```

#### Parameters

`levelModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLevelModelItem](CAMAPI.ModelFormerTypes.ICamApiLevelModelItem.md)\>

#### Returns

 [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

### <a id="CAMAPI_DotnetHelper_LevelModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLevelModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiLevelModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamApiLevelModelItem> levelModelItemCom, double value)
```

#### Parameters

`levelModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLevelModelItem](CAMAPI.ModelFormerTypes.ICamApiLevelModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_LevelModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiLevelModelItem__"></a> Stock\(ComWrapper<ICamApiLevelModelItem\>\)

```csharp
public static double Stock(this ComWrapper<ICamApiLevelModelItem> levelModelItemCom)
```

#### Parameters

`levelModelItemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiLevelModelItem](CAMAPI.ModelFormerTypes.ICamApiLevelModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

