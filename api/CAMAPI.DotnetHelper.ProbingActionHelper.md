# <a id="CAMAPI_DotnetHelper_ProbingActionHelper"></a> Class ProbingActionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for probing action interfaces.

```csharp
public static class ProbingActionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingActionHelper](CAMAPI.DotnetHelper.ProbingActionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetActionType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingAction__"></a> GetActionType\(ComWrapper<ICamApiProbingAction\>\)

Gets the XML type name of this action (e.g. "TSetToolOffsetCycleAction").

```csharp
public static string GetActionType(this ComWrapper<ICamApiProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingAction](CAMAPI.ModelFormerTypes.ICamApiProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetBooleanValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetBooleanValue\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the boolean value.

```csharp
public static bool GetBooleanValue(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCSNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetWcsProbingAction__"></a> GetCSNumber\(ComWrapper<ICamApiSetWcsProbingAction\>\)

Gets the CS number (e.g. 54 for G54).

```csharp
public static double GetCSNumber(this ComWrapper<ICamApiSetWcsProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetCaption\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the display caption (PropCaption field).

```csharp
public static string GetCaption(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetCode\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the postprocessor code (PropCode field).

```csharp
public static int GetCode(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetComponentNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWriteToReportProbingAction__"></a> GetComponentNumber\(ComWrapper<ICamApiWriteToReportProbingAction\>\)

Gets the component number for the report entry.

```csharp
public static int GetComponentNumber(this ComWrapper<ICamApiWriteToReportProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__"></a> GetCorrector1\(ComWrapper<ICamApiSetToolOffsetProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__"></a> GetCorrector1\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__"></a> GetCorrector1\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__"></a> GetCorrector1\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>\)

Gets the first corrector number.

```csharp
public static int GetCorrector1(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__"></a> GetCorrector2\(ComWrapper<ICamApiSetToolOffsetProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__"></a> GetCorrector2\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__"></a> GetCorrector2\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__"></a> GetCorrector2\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>\)

Gets the second corrector number.

```csharp
public static int GetCorrector2(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetDoubleValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetDoubleValue\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the double value.

```csharp
public static double GetDoubleValue(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetFeatureNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWriteToReportProbingAction__"></a> GetFeatureNumber\(ComWrapper<ICamApiWriteToReportProbingAction\>\)

Gets the feature number for the report entry.

```csharp
public static int GetFeatureNumber(this ComWrapper<ICamApiWriteToReportProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetIntegerValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetIntegerValue\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the integer value.

```csharp
public static int GetIntegerValue(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetOffsetMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetWcsProbingAction__"></a> GetOffsetMode\(ComWrapper<ICamApiSetWcsProbingAction\>\)

Gets the WCS offset mode.

```csharp
public static TProbingWcsOffsetMode GetOffsetMode(this ComWrapper<ICamApiSetWcsProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)\>

#### Returns

 [TProbingWcsOffsetMode](CAMAPI.ModelFormerTypes.TProbingWcsOffsetMode.md)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__"></a> GetProbeNumber\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>\)

Gets the probe number.

```csharp
public static int GetProbeNumber(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__"></a> GetProbeNumber\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>\)

Gets the probe number.

```csharp
public static int GetProbeNumber(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetPropType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetPropType\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the value type.

```csharp
public static TProbingCustomPropType GetPropType(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [TProbingCustomPropType](CAMAPI.ModelFormerTypes.TProbingCustomPropType.md)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetStringValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__"></a> GetStringValue\(ComWrapper<ICamApiCustomProbingAction\>\)

Gets the string value.

```csharp
public static string GetStringValue(this ComWrapper<ICamApiCustomProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__"></a> GetToolNumber\(ComWrapper<ICamApiSetToolOffsetProbingAction\>\)

Gets the tool number.

```csharp
public static int GetToolNumber(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_GetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__"></a> GetToolNumber\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>\)

Gets the tool number.

```csharp
public static int GetToolNumber(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetBooleanValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_Boolean_"></a> SetBooleanValue\(ComWrapper<ICamApiCustomProbingAction\>, bool\)

Sets the boolean value (also sets PropType to pcptBoolean).

```csharp
public static void SetBooleanValue(this ComWrapper<ICamApiCustomProbingAction> actionCom, bool value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCSNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetWcsProbingAction__System_Double_"></a> SetCSNumber\(ComWrapper<ICamApiSetWcsProbingAction\>, double\)

Sets the CS number.

```csharp
public static void SetCSNumber(this ComWrapper<ICamApiSetWcsProbingAction> actionCom, double value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_String_"></a> SetCaption\(ComWrapper<ICamApiCustomProbingAction\>, string\)

Sets the display caption.

```csharp
public static void SetCaption(this ComWrapper<ICamApiCustomProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_Int32_"></a> SetCode\(ComWrapper<ICamApiCustomProbingAction\>, int\)

Sets the postprocessor code.

```csharp
public static void SetCode(this ComWrapper<ICamApiCustomProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetComponentNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWriteToReportProbingAction__System_Int32_"></a> SetComponentNumber\(ComWrapper<ICamApiWriteToReportProbingAction\>, int\)

Sets the component number (switches to explicit mode).

```csharp
public static void SetComponentNumber(this ComWrapper<ICamApiWriteToReportProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamApiSetToolOffsetProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector1_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__System_Int32_"></a> SetCorrector1\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>, int\)

Sets the first corrector number.

```csharp
public static void SetCorrector1(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamApiSetToolOffsetProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetCorrector2_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__System_Int32_"></a> SetCorrector2\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>, int\)

Sets the second corrector number.

```csharp
public static void SetCorrector2(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetDoubleValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_Double_"></a> SetDoubleValue\(ComWrapper<ICamApiCustomProbingAction\>, double\)

Sets the double value (also sets PropType to pcptDouble).

```csharp
public static void SetDoubleValue(this ComWrapper<ICamApiCustomProbingAction> actionCom, double value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetFeatureNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiWriteToReportProbingAction__System_Int32_"></a> SetFeatureNumber\(ComWrapper<ICamApiWriteToReportProbingAction\>, int\)

Sets the feature number (switches to explicit mode).

```csharp
public static void SetFeatureNumber(this ComWrapper<ICamApiWriteToReportProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetIntegerValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_Int32_"></a> SetIntegerValue\(ComWrapper<ICamApiCustomProbingAction\>, int\)

Sets the integer value (also sets PropType to pcptInteger).

```csharp
public static void SetIntegerValue(this ComWrapper<ICamApiCustomProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetOffsetMode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetWcsProbingAction__CAMAPI_ModelFormerTypes_TProbingWcsOffsetMode_"></a> SetOffsetMode\(ComWrapper<ICamApiSetWcsProbingAction\>, TProbingWcsOffsetMode\)

Sets the WCS offset mode.

```csharp
public static void SetOffsetMode(this ComWrapper<ICamApiSetWcsProbingAction> actionCom, TProbingWcsOffsetMode value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)\>

`value` [TProbingWcsOffsetMode](CAMAPI.ModelFormerTypes.TProbingWcsOffsetMode.md)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibrateToolProbeProbingAction__System_Int32_"></a> SetProbeNumber\(ComWrapper<ICamApiCalibrateToolProbeProbingAction\>, int\)

Sets the probe number.

```csharp
public static void SetProbeNumber(this ComWrapper<ICamApiCalibrateToolProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetProbeNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCalibratePartProbeProbingAction__System_Int32_"></a> SetProbeNumber\(ComWrapper<ICamApiCalibratePartProbeProbingAction\>, int\)

Sets the probe number.

```csharp
public static void SetProbeNumber(this ComWrapper<ICamApiCalibratePartProbeProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetPropType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__CAMAPI_ModelFormerTypes_TProbingCustomPropType_"></a> SetPropType\(ComWrapper<ICamApiCustomProbingAction\>, TProbingCustomPropType\)

Sets the value type.

```csharp
public static void SetPropType(this ComWrapper<ICamApiCustomProbingAction> actionCom, TProbingCustomPropType value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [TProbingCustomPropType](CAMAPI.ModelFormerTypes.TProbingCustomPropType.md)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetStringValue_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomProbingAction__System_String_"></a> SetStringValue\(ComWrapper<ICamApiCustomProbingAction\>, string\)

Sets the string value (also sets PropType to pcptString).

```csharp
public static void SetStringValue(this ComWrapper<ICamApiCustomProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiSetToolOffsetProbingAction__System_Int32_"></a> SetToolNumber\(ComWrapper<ICamApiSetToolOffsetProbingAction\>, int\)

Sets the tool number.

```csharp
public static void SetToolNumber(this ComWrapper<ICamApiSetToolOffsetProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingActionHelper_SetToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCheckBrokenToolProbingAction__System_Int32_"></a> SetToolNumber\(ComWrapper<ICamApiCheckBrokenToolProbingAction\>, int\)

Sets the tool number.

```csharp
public static void SetToolNumber(this ComWrapper<ICamApiCheckBrokenToolProbingAction> actionCom, int value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

