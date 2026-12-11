# <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle"></a> Interface ICamApiProbingCycle

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D5720894-69A3-4D41-9312-9C578B6E32D2")]
public interface ICamApiProbingCycle
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_ActionsCount"></a> ActionsCount

```csharp
int ActionsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_Feed"></a> Feed

```csharp
TProbingFeed Feed { get; set; }
```

#### Property Value

 [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_FeedDistance"></a> FeedDistance

```csharp
double FeedDistance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_SubCode"></a> SubCode

```csharp
int SubCode { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_Transition"></a> Transition

```csharp
TProbingTransition Transition { get; set; }
```

#### Property Value

 [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddCalibratePartProbeAction"></a> AddCalibratePartProbeAction\(\)

```csharp
ICamApiCalibratePartProbeProbingAction AddCalibratePartProbeAction()
```

#### Returns

 [ICamApiCalibratePartProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibratePartProbeProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddCalibrateToolProbeAction"></a> AddCalibrateToolProbeAction\(\)

```csharp
ICamApiCalibrateToolProbeProbingAction AddCalibrateToolProbeAction()
```

#### Returns

 [ICamApiCalibrateToolProbeProbingAction](CAMAPI.ModelFormerTypes.ICamApiCalibrateToolProbeProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddCheckBrokenToolAction"></a> AddCheckBrokenToolAction\(\)

```csharp
ICamApiCheckBrokenToolProbingAction AddCheckBrokenToolAction()
```

#### Returns

 [ICamApiCheckBrokenToolProbingAction](CAMAPI.ModelFormerTypes.ICamApiCheckBrokenToolProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddCustomPropAction"></a> AddCustomPropAction\(\)

```csharp
ICamApiCustomProbingAction AddCustomPropAction()
```

#### Returns

 [ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddCustomPropGroupAction"></a> AddCustomPropGroupAction\(\)

```csharp
ICamApiCustomPropGroupProbingAction AddCustomPropGroupAction()
```

#### Returns

 [ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddSetToolOffsetAction"></a> AddSetToolOffsetAction\(\)

```csharp
ICamApiSetToolOffsetProbingAction AddSetToolOffsetAction()
```

#### Returns

 [ICamApiSetToolOffsetProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetToolOffsetProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddSetWcsAction"></a> AddSetWcsAction\(\)

```csharp
ICamApiSetWcsProbingAction AddSetWcsAction()
```

#### Returns

 [ICamApiSetWcsProbingAction](CAMAPI.ModelFormerTypes.ICamApiSetWcsProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_AddWriteToReportAction"></a> AddWriteToReportAction\(\)

```csharp
ICamApiWriteToReportProbingAction AddWriteToReportAction()
```

#### Returns

 [ICamApiWriteToReportProbingAction](CAMAPI.ModelFormerTypes.ICamApiWriteToReportProbingAction.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingCycle_GetAction_System_Int32_"></a> GetAction\(int\)

```csharp
ICamApiProbingAction GetAction(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiProbingAction](CAMAPI.ModelFormerTypes.ICamApiProbingAction.md)

