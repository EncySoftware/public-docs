# <a id="CAMIPC_DotnetHelper_ProbingCycleHelper"></a> Class ProbingCycleHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)

```csharp
public static class ProbingCycleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProbingCycleHelper](CAMIPC.DotnetHelper.ProbingCycleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddCalibratePartProbeAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddCalibratePartProbeAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Calibrate Part Probe action to this cycle.

```csharp
public static ComWrapper<ICamIpcCalibratePartProbeProbingAction> AddCalibratePartProbeAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddCalibrateToolProbeAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddCalibrateToolProbeAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Calibrate Tool Probe action to this cycle.

```csharp
public static ComWrapper<ICamIpcCalibrateToolProbeProbingAction> AddCalibrateToolProbeAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddCheckBrokenToolAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddCheckBrokenToolAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Check Broken Tool action to this cycle.

```csharp
public static ComWrapper<ICamIpcCheckBrokenToolProbingAction> AddCheckBrokenToolAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddCustomPropAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddCustomPropAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a standalone Custom Prop action to this cycle.

```csharp
public static ComWrapper<ICamIpcCustomProbingAction> AddCustomPropAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddCustomPropGroupAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddCustomPropGroupAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Custom Prop Group action to this cycle.

```csharp
public static ComWrapper<ICamIpcCustomPropGroupProbingAction> AddCustomPropGroupAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddSetToolOffsetAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddSetToolOffsetAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Set Tool Offset action to this cycle.

```csharp
public static ComWrapper<ICamIpcSetToolOffsetProbingAction> AddSetToolOffsetAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddSetWcsAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddSetWcsAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Set WCS action to this cycle.

```csharp
public static ComWrapper<ICamIpcSetWcsProbingAction> AddSetWcsAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_AddWriteToReportAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> AddWriteToReportAction\(ComWrapper<ICamIpcProbingCycle\>\)

Adds a Write To Report action to this cycle.

```csharp
public static ComWrapper<ICamIpcWriteToReportProbingAction> AddWriteToReportAction(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)\>

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetAction_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__System_Int32_"></a> GetAction\(ComWrapper<ICamIpcProbingCycle\>, int\)

Returns the action at the given zero-based index, or null if out of range.
Use [AsInstanceOf\<TTarget\>()](CAMAPI.DotnetHelper.ComWrapper-1.md#CAMAPI_DotnetHelper_ComWrapper_1_AsInstanceOf__1) to narrow to a typed interface.

```csharp
public static ComWrapper<ICamIpcProbingAction>? GetAction(this ComWrapper<ICamIpcProbingCycle> cycleCom, int index)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingAction](CAMIPC.ModelFormerTypes.ICamIpcProbingAction.md)\>?

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetActionsCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetActionsCount\(ComWrapper<ICamIpcProbingCycle\>\)

Returns the number of actions in this cycle's CycleActions array.

```csharp
public static int GetActionsCount(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetCaption\(ComWrapper<ICamIpcProbingCycle\>\)

Gets the display name of the cycle.

```csharp
public static string GetCaption(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetFeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetFeed\(ComWrapper<ICamIpcProbingCycle\>\)

Gets the feed type during transition.

```csharp
public static TProbingFeed GetFeed(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetFeedDistance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetFeedDistance\(ComWrapper<ICamIpcProbingCycle\>\)

Gets the feed distance.

```csharp
public static double GetFeedDistance(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetSubCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetSubCode\(ComWrapper<ICamIpcProbingCycle\>\)

Gets the postprocessor sub-code.

```csharp
public static int GetSubCode(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_GetTransition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__"></a> GetTransition\(ComWrapper<ICamIpcProbingCycle\>\)

Gets the transition type.

```csharp
public static TProbingTransition GetTransition(this ComWrapper<ICamIpcProbingCycle> cycleCom)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

#### Returns

 [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__System_String_"></a> SetCaption\(ComWrapper<ICamIpcProbingCycle\>, string\)

Sets the display name of the cycle.

```csharp
public static void SetCaption(this ComWrapper<ICamIpcProbingCycle> cycleCom, string value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_SetFeed_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__CAMAPI_ModelFormerTypes_TProbingFeed_"></a> SetFeed\(ComWrapper<ICamIpcProbingCycle\>, TProbingFeed\)

Sets the feed type during transition.

```csharp
public static void SetFeed(this ComWrapper<ICamIpcProbingCycle> cycleCom, TProbingFeed value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`value` [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_SetFeedDistance_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__System_Double_"></a> SetFeedDistance\(ComWrapper<ICamIpcProbingCycle\>, double\)

Sets the feed distance.

```csharp
public static void SetFeedDistance(this ComWrapper<ICamIpcProbingCycle> cycleCom, double value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_SetSubCode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__System_Int32_"></a> SetSubCode\(ComWrapper<ICamIpcProbingCycle\>, int\)

Sets the postprocessor sub-code.

```csharp
public static void SetSubCode(this ComWrapper<ICamIpcProbingCycle> cycleCom, int value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ProbingCycleHelper_SetTransition_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProbingCycle__CAMAPI_ModelFormerTypes_TProbingTransition_"></a> SetTransition\(ComWrapper<ICamIpcProbingCycle\>, TProbingTransition\)

Sets the transition type.

```csharp
public static void SetTransition(this ComWrapper<ICamIpcProbingCycle> cycleCom, TProbingTransition value)
```

#### Parameters

`cycleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProbingCycle](CAMIPC.ModelFormerTypes.ICamIpcProbingCycle.md)\>

`value` [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

