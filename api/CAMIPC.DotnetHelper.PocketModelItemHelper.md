# <a id="CAMIPC_DotnetHelper_PocketModelItemHelper"></a> Class PocketModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)

```csharp
public static class PocketModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PocketModelItemHelper](CAMIPC.DotnetHelper.PocketModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_AlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__"></a> AlternateFrontSide\(ComWrapper<ICamIpcPocketModelItem\>\)

Flip the positive side of the faces

```csharp
public static bool AlternateFrontSide(this ComWrapper<ICamIpcPocketModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_ContactMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__"></a> ContactMode\(ComWrapper<ICamIpcPocketModelItem\>\)

Contact tool mode (Center / Inside / Outside)

```csharp
public static TModelFormerZoneContactMode ContactMode(this ComWrapper<ICamIpcPocketModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

#### Returns

 [TModelFormerZoneContactMode](CAMAPI.ModelFormerTypes.TModelFormerZoneContactMode.md)

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_SetAlternateFrontSide_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__System_Boolean_"></a> SetAlternateFrontSide\(ComWrapper<ICamIpcPocketModelItem\>, bool\)

Set whether to flip the positive side of the faces

```csharp
public static void SetAlternateFrontSide(this ComWrapper<ICamIpcPocketModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_SetContactMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__CAMAPI_ModelFormerTypes_TModelFormerZoneContactMode_"></a> SetContactMode\(ComWrapper<ICamIpcPocketModelItem\>, TModelFormerZoneContactMode\)

Set contact tool mode

```csharp
public static void SetContactMode(this ComWrapper<ICamIpcPocketModelItem> itemCom, TModelFormerZoneContactMode value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

`value` [TModelFormerZoneContactMode](CAMAPI.ModelFormerTypes.TModelFormerZoneContactMode.md)

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcPocketModelItem\>, double\)

Set machining stock offset

```csharp
public static void SetStock(this ComWrapper<ICamIpcPocketModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_PocketModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcPocketModelItem__"></a> Stock\(ComWrapper<ICamIpcPocketModelItem\>\)

Machining stock offset

```csharp
public static double Stock(this ComWrapper<ICamIpcPocketModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcPocketModelItem](CAMIPC.ModelFormerTypes.ICamIpcPocketModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

