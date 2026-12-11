# <a id="CAMIPC_DotnetHelper_AreaModelItemHelper"></a> Class AreaModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcAreaModelItem](CAMIPC.ModelFormerTypes.ICamIpcAreaModelItem.md)

```csharp
public static class AreaModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[AreaModelItemHelper](CAMIPC.DotnetHelper.AreaModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_AreaModelItemHelper_Mode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem__"></a> Mode\(ComWrapper<ICamIpcAreaModelItem\>\)

Area mode

```csharp
public static TModelFormerAreaMode Mode(this ComWrapper<ICamIpcAreaModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcAreaModelItem](CAMIPC.ModelFormerTypes.ICamIpcAreaModelItem.md)\>

#### Returns

 [TModelFormerAreaMode](CAMAPI.ModelFormerTypes.TModelFormerAreaMode.md)

### <a id="CAMIPC_DotnetHelper_AreaModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcAreaModelItem\>, double\)

Set machining stock

```csharp
public static void SetStock(this ComWrapper<ICamIpcAreaModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcAreaModelItem](CAMIPC.ModelFormerTypes.ICamIpcAreaModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_AreaModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcAreaModelItem__"></a> Stock\(ComWrapper<ICamIpcAreaModelItem\>\)

Machining stock

```csharp
public static double Stock(this ComWrapper<ICamIpcAreaModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcAreaModelItem](CAMIPC.ModelFormerTypes.ICamIpcAreaModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

