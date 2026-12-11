# <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper"></a> Class CurveBridgeModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md) — a single bridge (tab)
on a 2D curve model item. Obtain via
[GetBridge(ComWrapper\<ICamIpcCurve2DModelItemWithBridges\>, int)](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMIPC_DotnetHelper_Curve2DModelItemWithBridgesHelper_GetBridge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges__System_Int32_) or
[AddBridge(ComWrapper\<ICamIpcCurve2DModelItemWithBridges\>, double)](CAMIPC.DotnetHelper.Curve2DModelItemWithBridgesHelper.md#CAMIPC_DotnetHelper_Curve2DModelItemWithBridgesHelper_AddBridge_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurve2DModelItemWithBridges__System_Double_).

```csharp
public static class CurveBridgeModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CurveBridgeModelItemHelper](CAMIPC.DotnetHelper.CurveBridgeModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_GetHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> GetHeight\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

Get explicit bridge height (Mode and Value).

```csharp
public static (TBridgeHeightMode Mode, double Value) GetHeight(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 \([TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md) [Mode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgeheightmode,system.double\-.mode), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgeheightmode,system.double\-.value)\)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_GetHeightIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> GetHeightIsDefault\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

True if bridge height is currently "By default".

```csharp
public static bool GetHeightIsDefault(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_GetSize_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> GetSize\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

Get explicit bridge size (Mode and Value).

```csharp
public static (TBridgeDimMode Mode, double Value) GetSize(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 \([TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [Mode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgedimmode,system.double\-.mode), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgedimmode,system.double\-.value)\)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_GetSizeIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> GetSizeIsDefault\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

True if bridge size is currently "By default".

```csharp
public static bool GetSizeIsDefault(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_IsInvalid_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> IsInvalid\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

True if the bridge is geometrically invalid (e.g. position overlaps another bridge
or curve limits).

```csharp
public static bool IsInvalid(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_Position_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__"></a> Position\(ComWrapper<ICamIpcCurveBridgeModelItem\>\)

Position of bridge center along the curve, as a percentage of the curve full length.
Valid range: 0..100. XML: BridgeCenterPercent.

```csharp
public static double Position(this ComWrapper<ICamIpcCurveBridgeModelItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_SetHeight_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__CAMAPI_ModelFormerTypes_TBridgeHeightMode_System_Double_"></a> SetHeight\(ComWrapper<ICamIpcCurveBridgeModelItem\>, TBridgeHeightMode, double\)

Set explicit bridge height. When Mode=FullHeight, Value is ignored.

```csharp
public static void SetHeight(this ComWrapper<ICamIpcCurveBridgeModelItem> com, TBridgeHeightMode mode, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

`mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_SetHeightIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__System_Boolean_"></a> SetHeightIsDefault\(ComWrapper<ICamIpcCurveBridgeModelItem\>, bool\)

Switch bridge height to "By default". XML: BridgeHeight.ValueType=Default.

```csharp
public static void SetHeightIsDefault(this ComWrapper<ICamIpcCurveBridgeModelItem> com, bool isDefault)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

`isDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_SetPosition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__System_Double_"></a> SetPosition\(ComWrapper<ICamIpcCurveBridgeModelItem\>, double\)

Set position of bridge center along the curve, as a percentage of the curve full length.
Valid range: 0..100.

```csharp
public static void SetPosition(this ComWrapper<ICamIpcCurveBridgeModelItem> com, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_SetSize_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetSize\(ComWrapper<ICamIpcCurveBridgeModelItem\>, TBridgeDimMode, double\)

Set explicit bridge size.
XML: BridgeSize.ValueType=Mode, BridgeSize.{Distance|Percent}Value=Value.

```csharp
public static void SetSize(this ComWrapper<ICamIpcCurveBridgeModelItem> com, TBridgeDimMode mode, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

`mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_CurveBridgeModelItemHelper_SetSizeIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCurveBridgeModelItem__System_Boolean_"></a> SetSizeIsDefault\(ComWrapper<ICamIpcCurveBridgeModelItem\>, bool\)

Switch bridge size to "By default" (operation default). XML: BridgeSize.ValueType=Default.

```csharp
public static void SetSizeIsDefault(this ComWrapper<ICamIpcCurveBridgeModelItem> com, bool isDefault)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCurveBridgeModelItem](CAMIPC.ModelFormerTypes.ICamIpcCurveBridgeModelItem.md)\>

`isDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

