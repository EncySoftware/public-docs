# <a id="CAMAPI_DotnetHelper_AreaModelItemHelper"></a> Class AreaModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiAreaModelItem](CAMAPI.ModelFormerTypes.ICamApiAreaModelItem.md)

```csharp
public static class AreaModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AreaModelItemHelper](CAMAPI.DotnetHelper.AreaModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_AreaModelItemHelper_Mode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiAreaModelItem__"></a> Mode\(ComWrapper<ICamApiAreaModelItem\>\)

Area mode

```csharp
public static TModelFormerAreaMode Mode(this ComWrapper<ICamApiAreaModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAreaModelItem](CAMAPI.ModelFormerTypes.ICamApiAreaModelItem.md)\>

#### Returns

 [TModelFormerAreaMode](CAMAPI.ModelFormerTypes.TModelFormerAreaMode.md)

### <a id="CAMAPI_DotnetHelper_AreaModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiAreaModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiAreaModelItem\>, double\)

Set machining stock

```csharp
public static void SetStock(this ComWrapper<ICamApiAreaModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAreaModelItem](CAMAPI.ModelFormerTypes.ICamApiAreaModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_AreaModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiAreaModelItem__"></a> Stock\(ComWrapper<ICamApiAreaModelItem\>\)

Machining stock

```csharp
public static double Stock(this ComWrapper<ICamApiAreaModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiAreaModelItem](CAMAPI.ModelFormerTypes.ICamApiAreaModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

