# <a id="CAMIPC_DotnetHelper_SolidModelItemHelper"></a> Class SolidModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md) — typed access to all 4 editable
TSolidItem properties (Stock + SewTolerance/BottomLevel/UseBottomLevel) over IPC.
Stock mirrors the inherited TFacesItem.Stock so callers don't need to QI between
Face and Solid IPC interfaces.

```csharp
public static class SolidModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SolidModelItemHelper](CAMIPC.DotnetHelper.SolidModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_BottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__"></a> BottomLevel\(ComWrapper<ICamIpcSolidModelItem\>\)

Z-level used as the bottom of the solid; only effective when UseBottomLevel = true.

```csharp
public static double BottomLevel(this ComWrapper<ICamIpcSolidModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_SetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__System_Double_"></a> SetBottomLevel\(ComWrapper<ICamIpcSolidModelItem\>, double\)

Z-level used as the bottom of the solid; only effective when UseBottomLevel = true.

```csharp
public static void SetBottomLevel(this ComWrapper<ICamIpcSolidModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_SetSewTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__System_Double_"></a> SetSewTolerance\(ComWrapper<ICamIpcSolidModelItem\>, double\)

Tolerance used when sewing the selected faces into a solid.

```csharp
public static void SetSewTolerance(this ComWrapper<ICamIpcSolidModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamIpcSolidModelItem\>, double\)

Machining stock offset (mirror of inherited TFacesItem.Stock).

```csharp
public static void SetStock(this ComWrapper<ICamIpcSolidModelItem> itemCom, double value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_SetUseBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__System_Boolean_"></a> SetUseBottomLevel\(ComWrapper<ICamIpcSolidModelItem\>, bool\)

When true, the solid is closed at BottomLevel; when false, the natural bottom of the faces is used.

```csharp
public static void SetUseBottomLevel(this ComWrapper<ICamIpcSolidModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_SewTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__"></a> SewTolerance\(ComWrapper<ICamIpcSolidModelItem\>\)

Tolerance used when sewing the selected faces into a solid.

```csharp
public static double SewTolerance(this ComWrapper<ICamIpcSolidModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_Stock_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__"></a> Stock\(ComWrapper<ICamIpcSolidModelItem\>\)

Machining stock offset (mirror of inherited TFacesItem.Stock).

```csharp
public static double Stock(this ComWrapper<ICamIpcSolidModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_SolidModelItemHelper_UseBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSolidModelItem__"></a> UseBottomLevel\(ComWrapper<ICamIpcSolidModelItem\>\)

When true, the solid is closed at BottomLevel; when false, the natural bottom of the faces is used.

```csharp
public static bool UseBottomLevel(this ComWrapper<ICamIpcSolidModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSolidModelItem](CAMIPC.ModelFormerTypes.ICamIpcSolidModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

