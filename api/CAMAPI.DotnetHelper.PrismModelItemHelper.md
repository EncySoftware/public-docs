# <a id="CAMAPI_DotnetHelper_PrismModelItemHelper"></a> Class PrismModelItemHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helpers for [ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md) — typed access to TopLevel, BottomLevel, Stock and AxisIndex
on prism items added via [AddPrismSelected(double, double, double, bool, int)](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithPrism.md#CAMAPI_ModelFormerTypes_ICamApiModelFormerWithPrism_AddPrismSelected_System_Double_System_Double_System_Double_System_Boolean_System_Int32_).

```csharp
public static class PrismModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PrismModelItemHelper](CAMAPI.DotnetHelper.PrismModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_GetAxisIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__"></a> GetAxisIndex\(ComWrapper<ICamApiPrismModelItem\>\)

```csharp
public static int GetAxisIndex(this ComWrapper<ICamApiPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_GetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__"></a> GetBottomLevel\(ComWrapper<ICamApiPrismModelItem\>\)

```csharp
public static double GetBottomLevel(this ComWrapper<ICamApiPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_GetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__"></a> GetStock\(ComWrapper<ICamApiPrismModelItem\>\)

```csharp
public static double GetStock(this ComWrapper<ICamApiPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_GetTopLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__"></a> GetTopLevel\(ComWrapper<ICamApiPrismModelItem\>\)

```csharp
public static double GetTopLevel(this ComWrapper<ICamApiPrismModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetAxisIndex_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem_System_Int32_"></a> SetAxisIndex\(ICamApiPrismModelItem, int\)

Set AxisIndex (0=ToolAxis, 1=ContourPlane, 2=X, 3=Y, 4=Z, 5=CustomVector). Throws on out-of-range.

```csharp
public static void SetAxisIndex(this ICamApiPrismModelItem prism, int value)
```

#### Parameters

`prism` [ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetAxisIndex_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__System_Int32_"></a> SetAxisIndex\(ComWrapper<ICamApiPrismModelItem\>, int\)

Set AxisIndex (0=ToolAxis, 1=ContourPlane, 2=X, 3=Y, 4=Z, 5=CustomVector). Throws on out-of-range.

```csharp
public static void SetAxisIndex(this ComWrapper<ICamApiPrismModelItem> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetBottomLevel_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem_System_Double_"></a> SetBottomLevel\(ICamApiPrismModelItem, double\)

Set BottomLevel. Throws on NaN/Infinity.

```csharp
public static void SetBottomLevel(this ICamApiPrismModelItem prism, double value)
```

#### Parameters

`prism` [ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetBottomLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__System_Double_"></a> SetBottomLevel\(ComWrapper<ICamApiPrismModelItem\>, double\)

Set BottomLevel. Throws on NaN/Infinity.

```csharp
public static void SetBottomLevel(this ComWrapper<ICamApiPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetStock_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem_System_Double_"></a> SetStock\(ICamApiPrismModelItem, double\)

Set Stock. Throws on NaN/Infinity.

```csharp
public static void SetStock(this ICamApiPrismModelItem prism, double value)
```

#### Parameters

`prism` [ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetStock_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__System_Double_"></a> SetStock\(ComWrapper<ICamApiPrismModelItem\>, double\)

Set Stock. Throws on NaN/Infinity.

```csharp
public static void SetStock(this ComWrapper<ICamApiPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetTopLevel_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem_System_Double_"></a> SetTopLevel\(ICamApiPrismModelItem, double\)

Set TopLevel. Throws on NaN/Infinity.

```csharp
public static void SetTopLevel(this ICamApiPrismModelItem prism, double value)
```

#### Parameters

`prism` [ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_PrismModelItemHelper_SetTopLevel_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiPrismModelItem__System_Double_"></a> SetTopLevel\(ComWrapper<ICamApiPrismModelItem\>, double\)

Set TopLevel. Throws on NaN/Infinity.

```csharp
public static void SetTopLevel(this ComWrapper<ICamApiPrismModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiPrismModelItem](CAMAPI.ModelFormerTypes.ICamApiPrismModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

