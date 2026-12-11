# <a id="CAMAPI_DotnetHelper_ProbingCycleHelper"></a> Class ProbingCycleHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)

```csharp
public static class ProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingCycleHelper](CAMAPI.DotnetHelper.ProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddCalibratePartProbeAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddCalibratePartProbeAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Calibrate Part Probe action (TCalibratePartProbeCycleAction) to this cycle.
Returns [ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiCalibratePartProbeProbingAction> AddCalibratePartProbeAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddCalibrateToolProbeAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddCalibrateToolProbeAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Calibrate Tool Probe action (TCalibrateToolProbeCycleAction) to this cycle.
Returns [ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiCalibrateToolProbeProbingAction> AddCalibrateToolProbeAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddCheckBrokenToolAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddCheckBrokenToolAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Check Broken Tool action (TCheckBrokenToolCycleAction) to this cycle.
Returns [ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiCheckBrokenToolProbingAction> AddCheckBrokenToolAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddCustomPropAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddCustomPropAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a standalone Custom Prop action (TProbingCycleCustomProp) to this cycle.
Returns [ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiCustomProbingAction> AddCustomPropAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddCustomPropGroupAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddCustomPropGroupAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Custom Prop Group action (TProbingCycleCustomPropGroup) to this cycle.
Returns [ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiCustomPropGroupProbingAction> AddCustomPropGroupAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddSetToolOffsetAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddSetToolOffsetAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Set Tool Offset action (TSetToolOffsetCycleAction) to this cycle.
Returns [ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiSetToolOffsetProbingAction> AddSetToolOffsetAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddSetWcsAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddSetWcsAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Set WCS action (TSetWCSCycleAction) to this cycle.
Returns [ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiSetWcsProbingAction> AddSetWcsAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_AddWriteToReportAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> AddWriteToReportAction\(ComWrapper<ICamApiProbingCycle\>\)

Adds a Write To Report action (TWriteToReportCycleAction) to this cycle.
Returns [ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md) directly.

```csharp
public static ComWrapper<ICamApiWriteToReportProbingAction> AddWriteToReportAction(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetAction_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__System_Int32_"></a> GetAction\(ComWrapper<ICamApiProbingCycle\>, int\)

Returns the action at the given zero-based index, or null if out of range.
Use [AsInstanceOf\<TTarget\>()](CAMAPI.DotnetHelper.ComWrapper-1.md#CAMAPI_DotnetHelper_ComWrapper_1_AsInstanceOf__1) to narrow to a typed interface.

```csharp
public static ComWrapper<ICamApiProbingAction>? GetAction(this ComWrapper<ICamApiProbingCycle> cycleCom, int index)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingAction](CAMAPI.ModelFormerTypes.ICamApiProbingAction.md)\>?

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetActionsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetActionsCount\(ComWrapper<ICamApiProbingCycle\>\)

Returns the number of actions in this cycle's CycleActions array.

```csharp
public static int GetActionsCount(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetCaption\(ComWrapper<ICamApiProbingCycle\>\)

Gets the display name of the cycle.

```csharp
public static string GetCaption(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetFeed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetFeed\(ComWrapper<ICamApiProbingCycle\>\)

Gets the feed type during transition.

```csharp
public static TProbingFeed GetFeed(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetFeedDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetFeedDistance\(ComWrapper<ICamApiProbingCycle\>\)

Gets the feed distance.

```csharp
public static double GetFeedDistance(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetSubCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetSubCode\(ComWrapper<ICamApiProbingCycle\>\)

Gets the postprocessor sub-code.

```csharp
public static int GetSubCode(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_GetTransition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__"></a> GetTransition\(ComWrapper<ICamApiProbingCycle\>\)

Gets the transition type.

```csharp
public static TProbingTransition GetTransition(this ComWrapper<ICamApiProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

#### Returns

 [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__System_String_"></a> SetCaption\(ComWrapper<ICamApiProbingCycle\>, string\)

Sets the display name of the cycle.

```csharp
public static void SetCaption(this ComWrapper<ICamApiProbingCycle> cycleCom, string value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_SetFeed_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__CAMAPI_ModelFormerTypes_TProbingFeed_"></a> SetFeed\(ComWrapper<ICamApiProbingCycle\>, TProbingFeed\)

Sets the feed type during transition.

```csharp
public static void SetFeed(this ComWrapper<ICamApiProbingCycle> cycleCom, TProbingFeed value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`value` [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_SetFeedDistance_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__System_Double_"></a> SetFeedDistance\(ComWrapper<ICamApiProbingCycle\>, double\)

Sets the feed distance.

```csharp
public static void SetFeedDistance(this ComWrapper<ICamApiProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_SetSubCode_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__System_Int32_"></a> SetSubCode\(ComWrapper<ICamApiProbingCycle\>, int\)

Sets the postprocessor sub-code.

```csharp
public static void SetSubCode(this ComWrapper<ICamApiProbingCycle> cycleCom, int value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_ProbingCycleHelper_SetTransition_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiProbingCycle__CAMAPI_ModelFormerTypes_TProbingTransition_"></a> SetTransition\(ComWrapper<ICamApiProbingCycle\>, TProbingTransition\)

Sets the transition type.

```csharp
public static void SetTransition(this ComWrapper<ICamApiProbingCycle> cycleCom, TProbingTransition value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiProbingCycle](CAMAPI.ModelFormerTypes.ICamApiProbingCycle.md)\>

`value` [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

