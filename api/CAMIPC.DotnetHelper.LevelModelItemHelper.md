# <a id="CAMIPC_DotnetHelper_LevelModelItemHelper"></a> Class LevelModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcLevelModelItem](CAMIPC.ModelFormerTypes.ICamIpcLevelModelItem.md)

```csharp
public static class LevelModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LevelModelItemHelper](CAMIPC.DotnetHelper.LevelModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_LevelModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem__"></a> GetStock\(ComWrapper<ICamIpcLevelModelItem\>\)

```csharp
public static double GetStock(this ComWrapper<ICamIpcLevelModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLevelModelItem](CAMIPC.ModelFormerTypes.ICamIpcLevelModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_LevelModelItemHelper_LevelType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem__"></a> LevelType\(ComWrapper<ICamIpcLevelModelItem\>\)

```csharp
public static TModelFormerLevelType LevelType(this ComWrapper<ICamIpcLevelModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLevelModelItem](CAMIPC.ModelFormerTypes.ICamIpcLevelModelItem.md)\>

#### Returns

 [TModelFormerLevelType](CAMAPI.ModelFormerTypes.TModelFormerLevelType.md)

### <a id="CAMIPC_DotnetHelper_LevelModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcLevelModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcLevelModelItem\>, double\)

```csharp
public static void SetStock(this ComWrapper<ICamIpcLevelModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcLevelModelItem](CAMIPC.ModelFormerTypes.ICamIpcLevelModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

