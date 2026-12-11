# <a id="CAMIPC_DotnetHelper_ProbingActionHelper"></a> Class ProbingActionHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for probing action interfaces.

```csharp
public static class ProbingActionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingActionHelper](CAMIPC.DotnetHelper.ProbingActionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_AddProp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction__"></a> AddProp\(ComWrapper<ICamIpcCustomPropGroupProbingAction\>\)

Adds a new custom property to this group and returns it.

```csharp
public static ComWrapper<ICamIpcCustomProbingAction> AddProp(this ComWrapper<ICamIpcCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetActionType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingAction__"></a> GetActionType\(ComWrapper<ICamIpcProbingAction\>\)

Gets the XML type name of this action (e.g. "TSetToolOffsetCycleAction").

```csharp
public static string GetActionType(this ComWrapper<ICamIpcProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingAction](CAMIPC.ModelFormerTypes.ICamIpcProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetBooleanValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetBooleanValue\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the boolean value.

```csharp
public static bool GetBooleanValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCSNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetWcsProbingAction__"></a> GetCSNumber\(ComWrapper<ICamIpcSetWcsProbingAction\>\)

Gets the CS number (e.g. 54 for G54).

```csharp
public static double GetCSNumber(this ComWrapper<ICamIpcSetWcsProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetCaption\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the display caption.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetCode\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the postprocessor code.

```csharp
public static int GetCode(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetComponentNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWriteToReportProbingAction__"></a> GetComponentNumber\(ComWrapper<ICamIpcWriteToReportProbingAction\>\)

Gets the component number for the report entry.

```csharp
public static int GetComponentNumber(this ComWrapper<ICamIpcWriteToReportProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__"></a> GetCorrector1\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__"></a> GetCorrector1\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__"></a> GetCorrector1\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__"></a> GetCorrector1\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__"></a> GetCorrector2\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__"></a> GetCorrector2\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__"></a> GetCorrector2\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__"></a> GetCorrector2\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetDoubleValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetDoubleValue\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the double value.

```csharp
public static double GetDoubleValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetFeatureNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWriteToReportProbingAction__"></a> GetFeatureNumber\(ComWrapper<ICamIpcWriteToReportProbingAction\>\)

Gets the feature number for the report entry.

```csharp
public static int GetFeatureNumber(this ComWrapper<ICamIpcWriteToReportProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetGroupCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction__"></a> GetGroupCaption\(ComWrapper<ICamIpcCustomPropGroupProbingAction\>\)

Gets the group caption.

```csharp
public static string GetGroupCaption(this ComWrapper<ICamIpcCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetIntegerValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetIntegerValue\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the integer value.

```csharp
public static int GetIntegerValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetOffsetMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetWcsProbingAction__"></a> GetOffsetMode\(ComWrapper<ICamIpcSetWcsProbingAction\>\)

Gets the WCS offset mode.

```csharp
public static TProbingWcsOffsetMode GetOffsetMode(this ComWrapper<ICamIpcSetWcsProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)\>

#### Returns

 [TProbingWcsOffsetMode](CAMAPI.ModelFormerTypes.TProbingWcsOffsetMode.md)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__"></a> GetProbeNumber\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>\)

Gets the probe number.

```csharp
public static int GetProbeNumber(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__"></a> GetProbeNumber\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>\)

Gets the probe number.

```csharp
public static int GetProbeNumber(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetProp_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction__System_Int32_"></a> GetProp\(ComWrapper<ICamIpcCustomPropGroupProbingAction\>, int\)

Returns the custom property at the given zero-based index.

```csharp
public static ComWrapper<ICamIpcCustomProbingAction>? GetProp(this ComWrapper<ICamIpcCustomPropGroupProbingAction> actionCom, int index)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>?

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetPropCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction__"></a> GetPropCount\(ComWrapper<ICamIpcCustomPropGroupProbingAction\>\)

Returns the number of custom properties in this group.

```csharp
public static int GetPropCount(this ComWrapper<ICamIpcCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetPropType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetPropType\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the value type.

```csharp
public static TProbingCustomPropType GetPropType(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [TProbingCustomPropType](CAMAPI.ModelFormerTypes.TProbingCustomPropType.md)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetStringValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__"></a> GetStringValue\(ComWrapper<ICamIpcCustomProbingAction\>\)

Gets the string value.

```csharp
public static string GetStringValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__"></a> GetToolNumber\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>\)

Gets the tool number.

```csharp
public static int GetToolNumber(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_GetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__"></a> GetToolNumber\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>\)

Gets the tool number.

```csharp
public static int GetToolNumber(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetBooleanValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_Boolean_"></a> SetBooleanValue\(ComWrapper<ICamIpcCustomProbingAction\>, bool\)

Sets the boolean value (also sets PropType to pcptBoolean).

```csharp
public static void SetBooleanValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom, bool value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCSNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetWcsProbingAction__System_Double_"></a> SetCSNumber\(ComWrapper<ICamIpcSetWcsProbingAction\>, double\)

Sets the CS number.

```csharp
public static void SetCSNumber(this ComWrapper<ICamIpcSetWcsProbingAction> actionCom, double value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_String_"></a> SetCaption\(ComWrapper<ICamIpcCustomProbingAction\>, string\)

Sets the display caption.

```csharp
public static void SetCaption(this ComWrapper<ICamIpcCustomProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_Int32_"></a> SetCode\(ComWrapper<ICamIpcCustomProbingAction\>, int\)

Sets the postprocessor code.

```csharp
public static void SetCode(this ComWrapper<ICamIpcCustomProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetComponentNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWriteToReportProbingAction__System_Int32_"></a> SetComponentNumber\(ComWrapper<ICamIpcWriteToReportProbingAction\>, int\)

Sets the component number.

```csharp
public static void SetComponentNumber(this ComWrapper<ICamIpcWriteToReportProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetDoubleValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_Double_"></a> SetDoubleValue\(ComWrapper<ICamIpcCustomProbingAction\>, double\)

Sets the double value (also sets PropType to pcptDouble).

```csharp
public static void SetDoubleValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom, double value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetFeatureNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcWriteToReportProbingAction__System_Int32_"></a> SetFeatureNumber\(ComWrapper<ICamIpcWriteToReportProbingAction\>, int\)

Sets the feature number.

```csharp
public static void SetFeatureNumber(this ComWrapper<ICamIpcWriteToReportProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetGroupCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomPropGroupProbingAction__System_String_"></a> SetGroupCaption\(ComWrapper<ICamIpcCustomPropGroupProbingAction\>, string\)

Sets the group caption.

```csharp
public static void SetGroupCaption(this ComWrapper<ICamIpcCustomPropGroupProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetIntegerValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_Int32_"></a> SetIntegerValue\(ComWrapper<ICamIpcCustomProbingAction\>, int\)

Sets the integer value (also sets PropType to pcptInteger).

```csharp
public static void SetIntegerValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetOffsetMode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetWcsProbingAction__CAMAPI_ModelFormerTypes_TProbingWcsOffsetMode_"></a> SetOffsetMode\(ComWrapper<ICamIpcSetWcsProbingAction\>, TProbingWcsOffsetMode\)

Sets the WCS offset mode.

```csharp
public static void SetOffsetMode(this ComWrapper<ICamIpcSetWcsProbingAction> actionCom, TProbingWcsOffsetMode value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)\>

`value` [TProbingWcsOffsetMode](CAMAPI.ModelFormerTypes.TProbingWcsOffsetMode.md)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibrateToolProbeProbingAction__System_Int32_"></a> SetProbeNumber\(ComWrapper<ICamIpcCalibrateToolProbeProbingAction\>, int\)

Sets the probe number.

```csharp
public static void SetProbeNumber(this ComWrapper<ICamIpcCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCalibratePartProbeProbingAction__System_Int32_"></a> SetProbeNumber\(ComWrapper<ICamIpcCalibratePartProbeProbingAction\>, int\)

Sets the probe number.

```csharp
public static void SetProbeNumber(this ComWrapper<ICamIpcCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetPropType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__CAMAPI_ModelFormerTypes_TProbingCustomPropType_"></a> SetPropType\(ComWrapper<ICamIpcCustomProbingAction\>, TProbingCustomPropType\)

Sets the value type.

```csharp
public static void SetPropType(this ComWrapper<ICamIpcCustomProbingAction> actionCom, TProbingCustomPropType value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [TProbingCustomPropType](CAMAPI.ModelFormerTypes.TProbingCustomPropType.md)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetStringValue_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCustomProbingAction__System_String_"></a> SetStringValue\(ComWrapper<ICamIpcCustomProbingAction\>, string\)

Sets the string value (also sets PropType to pcptString).

```csharp
public static void SetStringValue(this ComWrapper<ICamIpcCustomProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcSetToolOffsetProbingAction__System_Int32_"></a> SetToolNumber\(ComWrapper<ICamIpcSetToolOffsetProbingAction\>, int\)

Sets the tool number.

```csharp
public static void SetToolNumber(this ComWrapper<ICamIpcSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingActionHelper_SetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcCheckBrokenToolProbingAction__System_Int32_"></a> SetToolNumber\(ComWrapper<ICamIpcCheckBrokenToolProbingAction\>, int\)

Sets the tool number.

```csharp
public static void SetToolNumber(this ComWrapper<ICamIpcCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

