# <a id="CAMAPI_DotnetHelper_SolidModelItemHelper"></a> Class SolidModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helpers for [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md) — typed access to all 4 editable TSolidItem
properties (Stock + SewTolerance/BottomLevel/UseBottomLevel). Stock mirrors the inherited
TFacesItem.Stock so callers don't need to QI between Face and Solid interfaces.

Each setter has two flavors:
- <code>SetX(value)</code> — throws when validation fails (NaN/Infinity, non-positive SewTolerance,
  or BottomLevel out of geometry Z range while UseBottomLevel is true).
- <code>TrySetX(value, out status)</code> — returns [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md) instead of throwing.

Two binding surfaces are exposed: extension methods on the raw [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)
(for use inside <code>ComWrapper.Invoke</code> after an <code>is</code>-cast) and on
[ComWrapper\<T\>](CAMAPI.DotnetHelper.ComWrapper-1.md) (for ordinary scenario code).

```csharp
public static class SolidModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[SolidModelItemHelper](CAMAPI.DotnetHelper.SolidModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_GetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__"></a> GetBottomLevel\(ComWrapper<ICamApiSolidModelItem\>\)

```csharp
public static double GetBottomLevel(this ComWrapper<ICamApiSolidModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_GetSewTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__"></a> GetSewTolerance\(ComWrapper<ICamApiSolidModelItem\>\)

```csharp
public static double GetSewTolerance(this ComWrapper<ICamApiSolidModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__"></a> GetStock\(ComWrapper<ICamApiSolidModelItem\>\)

```csharp
public static double GetStock(this ComWrapper<ICamApiSolidModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_GetUseBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__"></a> GetUseBottomLevel\(ComWrapper<ICamApiSolidModelItem\>\)

```csharp
public static bool GetUseBottomLevel(this ComWrapper<ICamApiSolidModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetBottomLevel_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem_System_Double_"></a> SetBottomLevel\(ICamApiSolidModelItem, double\)

Z-level used as the bottom of the solid; only effective when UseBottomLevel = true.

```csharp
public static void SetBottomLevel(this ICamApiSolidModelItem solid, double value)
```

#### Parameters

`solid` [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_"></a> SetBottomLevel\(ComWrapper<ICamApiSolidModelItem\>, double\)

Z-level used as the bottom of the solid; only effective when UseBottomLevel = true.

```csharp
public static void SetBottomLevel(this ComWrapper<ICamApiSolidModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetSewTolerance_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem_System_Double_"></a> SetSewTolerance\(ICamApiSolidModelItem, double\)

Tolerance used when sewing selected faces into a solid.

```csharp
public static void SetSewTolerance(this ICamApiSolidModelItem solid, double value)
```

#### Parameters

`solid` [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetSewTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_"></a> SetSewTolerance\(ComWrapper<ICamApiSolidModelItem\>, double\)

Tolerance used when sewing selected faces into a solid.

```csharp
public static void SetSewTolerance(this ComWrapper<ICamApiSolidModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetStock_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem_System_Double_"></a> SetStock\(ICamApiSolidModelItem, double\)

Machining stock offset (mirror of inherited TFacesItem.Stock).

```csharp
public static void SetStock(this ICamApiSolidModelItem solid, double value)
```

#### Parameters

`solid` [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiSolidModelItem\>, double\)

Machining stock offset (mirror of inherited TFacesItem.Stock).

```csharp
public static void SetStock(this ComWrapper<ICamApiSolidModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetUseBottomLevel_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem_System_Boolean_"></a> SetUseBottomLevel\(ICamApiSolidModelItem, bool\)

When true, the solid is closed at BottomLevel; when false, the natural bottom of the faces is used.

```csharp
public static void SetUseBottomLevel(this ICamApiSolidModelItem solid, bool value)
```

#### Parameters

`solid` [ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_SetUseBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Boolean_"></a> SetUseBottomLevel\(ComWrapper<ICamApiSolidModelItem\>, bool\)

When true, the solid is closed at BottomLevel; when false, the natural bottom of the faces is used.

```csharp
public static void SetUseBottomLevel(this ComWrapper<ICamApiSolidModelItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_TrySetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetBottomLevel\(ComWrapper<ICamApiSolidModelItem\>, double, out TResultStatus\)

Z-level used as the bottom of the solid; only effective when UseBottomLevel = true.

```csharp
public static void TrySetBottomLevel(this ComWrapper<ICamApiSolidModelItem> com, double value, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_TrySetSewTolerance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetSewTolerance\(ComWrapper<ICamApiSolidModelItem\>, double, out TResultStatus\)

Tolerance used when sewing selected faces into a solid.

```csharp
public static void TrySetSewTolerance(this ComWrapper<ICamApiSolidModelItem> com, double value, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_TrySetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetStock\(ComWrapper<ICamApiSolidModelItem\>, double, out TResultStatus\)

Machining stock offset (mirror of inherited TFacesItem.Stock).

```csharp
public static void TrySetStock(this ComWrapper<ICamApiSolidModelItem> com, double value, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_DotnetHelper_SolidModelItemHelper_TrySetUseBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSolidModelItem__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetUseBottomLevel\(ComWrapper<ICamApiSolidModelItem\>, bool, out TResultStatus\)

When true, the solid is closed at BottomLevel; when false, the natural bottom of the faces is used.

```csharp
public static void TrySetUseBottomLevel(this ComWrapper<ICamApiSolidModelItem> com, bool value, out TResultStatus status)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSolidModelItem](CAMAPI.ModelFormerTypes.ICamApiSolidModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

