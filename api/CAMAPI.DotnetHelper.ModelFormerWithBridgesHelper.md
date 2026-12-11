# <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper"></a> Class ModelFormerWithBridgesHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiModelFormerWithBridges](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBridges.md) and [ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md).
Mirrors the "Add tabs" UI dialog for contour-based operations (TSTCurveOp descendants).

```csharp
public static class ModelFormerWithBridgesHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerWithBridgesHelper](CAMAPI.DotnetHelper.ModelFormerWithBridgesHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_AsWithBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormer__"></a> AsWithBridges\(ComWrapper<ICamApiModelFormer\>\)

QueryInterface on a generic [ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md). Check <code>.IsNull</code>
if the former does not support bridges (i.e. the underlying operation is not a
TSTCurveOp descendant).

```csharp
public static ComWrapper<ICamApiModelFormerWithBridges> AsWithBridges(this ComWrapper<ICamApiModelFormer> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormer](CAMAPI.ModelFormerTypes.ICamApiModelFormer.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBridges](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBridges.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_ClearBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges__System_Boolean_"></a> ClearBridges\(ComWrapper<ICamApiModelFormerWithBridges\>, bool\)

Remove bridges from curves. If <code class="paramref">selectedOnly</code> is true, only
selected curves are cleared. Returns <code>true</code> if anything was removed.
Throws if the server reports a failure via TResultStatus.

```csharp
public static bool ClearBridges(this ComWrapper<ICamApiModelFormerWithBridges> formerCom, bool selectedOnly)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBridges](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBridges.md)\>

`selectedOnly` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_CreateBridgeParams_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges__"></a> CreateBridgeParams\(ComWrapper<ICamApiModelFormerWithBridges\>\)

Create a fresh parameters object populated with the same defaults as the
UI "Add tabs" dialog opens with.

```csharp
public static ComWrapper<ICamApiBridgeParams> CreateBridgeParams(this ComWrapper<ICamApiModelFormerWithBridges> formerCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBridges](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBridges.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GenerateBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiModelFormerWithBridges__CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GenerateBridges\(ComWrapper<ICamApiModelFormerWithBridges\>, ComWrapper<ICamApiBridgeParams\>\)

Compute and assign bridges to curves according to <code class="paramref">paramsCom</code>.
Returns <code>true</code> if at least one curve received bridges.
Throws if the server reports a failure via TResultStatus.

```csharp
public static bool GenerateBridges(this ComWrapper<ICamApiModelFormerWithBridges> formerCom, ComWrapper<ICamApiBridgeParams> paramsCom)
```

#### Parameters

`formerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiModelFormerWithBridges](CAMAPI.ModelFormerTypes.ICamApiModelFormerWithBridges.md)\>

`paramsCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetReplaceExistingBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetReplaceExistingBridges\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static bool GetReplaceExistingBridges(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetScope_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetScope\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static TBridgeScope GetScope(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [TBridgeScope](CAMAPI.ModelFormerTypes.TBridgeScope.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetSelectedOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetSelectedOnly\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static bool GetSelectedOnly(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetStrategyIsAreaDensity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetStrategyIsAreaDensity\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static (bool IsActive, TBridgeDimMode AreaDensityMode, double AreaDensityValue, int MinimalBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue) GetStrategyIsAreaDensity(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.isactive), [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [AreaDensityMode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.areadensitymode), [double](https://learn.microsoft.com/dotnet/api/system.double) [AreaDensityValue](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.areadensityvalue), [int](https://learn.microsoft.com/dotnet/api/system.int32) [MinimalBridgeCount](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.minimalbridgecount), [bool](https://learn.microsoft.com/dotnet/api/system.boolean) [AvoidCorners](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.avoidcorners), [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [MergeTabsValueMode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvaluemode), [double](https://learn.microsoft.com/dotnet/api/system.double) [MergeTabsValue](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvalue)\)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetStrategyIsLinearDensity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetStrategyIsLinearDensity\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static (bool IsActive, TBridgeDimMode LinearDensityMode, double LinearDensityValue, int MinimalBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue) GetStrategyIsLinearDensity(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.isactive), [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [LinearDensityMode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.lineardensitymode), [double](https://learn.microsoft.com/dotnet/api/system.double) [LinearDensityValue](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.lineardensityvalue), [int](https://learn.microsoft.com/dotnet/api/system.int32) [MinimalBridgeCount](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.minimalbridgecount), [bool](https://learn.microsoft.com/dotnet/api/system.boolean) [AvoidCorners](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.avoidcorners), [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [MergeTabsValueMode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvaluemode), [double](https://learn.microsoft.com/dotnet/api/system.double) [MergeTabsValue](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,camapi.modelformertypes.tbridgedimmode,system.double,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvalue)\)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetStrategyIsQuantityPerCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetStrategyIsQuantityPerCount\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static (bool IsActive, int DesiredBridgeCount, bool AvoidCorners, TBridgeDimMode MergeTabsValueMode, double MergeTabsValue) GetStrategyIsQuantityPerCount(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 \([bool](https://learn.microsoft.com/dotnet/api/system.boolean) [IsActive](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.isactive), [int](https://learn.microsoft.com/dotnet/api/system.int32) [DesiredBridgeCount](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.desiredbridgecount), [bool](https://learn.microsoft.com/dotnet/api/system.boolean) [AvoidCorners](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.avoidcorners), [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [MergeTabsValueMode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvaluemode), [double](https://learn.microsoft.com/dotnet/api/system.double) [MergeTabsValue](https://learn.microsoft.com/dotnet/api/system.valuetuple\-system.boolean,system.int32,system.boolean,camapi.modelformertypes.tbridgedimmode,system.double\-.mergetabsvalue)\)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetTabHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetTabHeight\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static (TBridgeHeightMode Mode, double Value) GetTabHeight(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 \([TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md) [Mode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgeheightmode,system.double\-.mode), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgeheightmode,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetTabHeightIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetTabHeightIsDefault\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static bool GetTabHeightIsDefault(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetTabSize_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetTabSize\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static (TBridgeDimMode Mode, double Value) GetTabSize(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 \([TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md) [Mode](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgedimmode,system.double\-.mode), [double](https://learn.microsoft.com/dotnet/api/system.double) [Value](https://learn.microsoft.com/dotnet/api/system.valuetuple\-camapi.modelformertypes.tbridgedimmode,system.double\-.value)\)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_GetTabSizeIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__"></a> GetTabSizeIsDefault\(ComWrapper<ICamApiBridgeParams\>\)

```csharp
public static bool GetTabSizeIsDefault(this ComWrapper<ICamApiBridgeParams> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetReplaceExistingBridges_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__System_Boolean_"></a> SetReplaceExistingBridges\(ComWrapper<ICamApiBridgeParams\>, bool\)

```csharp
public static void SetReplaceExistingBridges(this ComWrapper<ICamApiBridgeParams> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetScope_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__CAMAPI_ModelFormerTypes_TBridgeScope_"></a> SetScope\(ComWrapper<ICamApiBridgeParams\>, TBridgeScope\)

```csharp
public static void SetScope(this ComWrapper<ICamApiBridgeParams> com, TBridgeScope scope)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`scope` [TBridgeScope](CAMAPI.ModelFormerTypes.TBridgeScope.md)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetSelectedOnly_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__System_Boolean_"></a> SetSelectedOnly\(ComWrapper<ICamApiBridgeParams\>, bool\)

```csharp
public static void SetSelectedOnly(this ComWrapper<ICamApiBridgeParams> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetStrategyIsAreaDensity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsAreaDensity\(ComWrapper<ICamApiBridgeParams\>, TBridgeDimMode, double, int, bool, TBridgeDimMode, double\)

```csharp
public static void SetStrategyIsAreaDensity(this ComWrapper<ICamApiBridgeParams> com, TBridgeDimMode areaDensityMode, double areaDensityValue, int minimalBridgeCount, bool avoidCorners, TBridgeDimMode mergeTabsValueMode, double mergeTabsValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`areaDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`areaDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`minimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`avoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`mergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`mergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetStrategyIsLinearDensity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsLinearDensity\(ComWrapper<ICamApiBridgeParams\>, TBridgeDimMode, double, int, bool, TBridgeDimMode, double\)

```csharp
public static void SetStrategyIsLinearDensity(this ComWrapper<ICamApiBridgeParams> com, TBridgeDimMode linearDensityMode, double linearDensityValue, int minimalBridgeCount, bool avoidCorners, TBridgeDimMode mergeTabsValueMode, double mergeTabsValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`linearDensityMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`linearDensityValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

`minimalBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`avoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`mergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`mergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetStrategyIsQuantityPerCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__System_Int32_System_Boolean_CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetStrategyIsQuantityPerCount\(ComWrapper<ICamApiBridgeParams\>, int, bool, TBridgeDimMode, double\)

```csharp
public static void SetStrategyIsQuantityPerCount(this ComWrapper<ICamApiBridgeParams> com, int desiredBridgeCount, bool avoidCorners, TBridgeDimMode mergeTabsValueMode, double mergeTabsValue)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`desiredBridgeCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`avoidCorners` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`mergeTabsValueMode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`mergeTabsValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetTabHeight_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__CAMAPI_ModelFormerTypes_TBridgeHeightMode_System_Double_"></a> SetTabHeight\(ComWrapper<ICamApiBridgeParams\>, TBridgeHeightMode, double\)

```csharp
public static void SetTabHeight(this ComWrapper<ICamApiBridgeParams> com, TBridgeHeightMode mode, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`mode` [TBridgeHeightMode](CAMAPI.ModelFormerTypes.TBridgeHeightMode.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetTabHeightIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__System_Boolean_"></a> SetTabHeightIsDefault\(ComWrapper<ICamApiBridgeParams\>, bool\)

```csharp
public static void SetTabHeightIsDefault(this ComWrapper<ICamApiBridgeParams> com, bool isDefault)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`isDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetTabSize_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__CAMAPI_ModelFormerTypes_TBridgeDimMode_System_Double_"></a> SetTabSize\(ComWrapper<ICamApiBridgeParams\>, TBridgeDimMode, double\)

```csharp
public static void SetTabSize(this ComWrapper<ICamApiBridgeParams> com, TBridgeDimMode mode, double value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`mode` [TBridgeDimMode](CAMAPI.ModelFormerTypes.TBridgeDimMode.md)

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ModelFormerWithBridgesHelper_SetTabSizeIsDefault_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiBridgeParams__System_Boolean_"></a> SetTabSizeIsDefault\(ComWrapper<ICamApiBridgeParams\>, bool\)

```csharp
public static void SetTabSizeIsDefault(this ComWrapper<ICamApiBridgeParams> com, bool isDefault)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiBridgeParams](CAMAPI.ModelFormerTypes.ICamApiBridgeParams.md)\>

`isDefault` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

