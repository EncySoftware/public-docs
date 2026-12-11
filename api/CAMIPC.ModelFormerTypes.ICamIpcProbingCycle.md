# <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle"></a> Interface ICamIpcProbingCycle

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2D1EF45E-35BD-40F8-BCDA-40CC3F80E32B")]
public interface ICamIpcProbingCycle
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_ActionsCount"></a> ActionsCount

```csharp
int ActionsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_Caption"></a> Caption

```csharp
string Caption { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_Feed"></a> Feed

```csharp
TProbingFeed Feed { get; set; }
```

#### Property Value

 [TProbingFeed](CAMAPI.ModelFormerTypes.TProbingFeed.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_FeedDistance"></a> FeedDistance

```csharp
double FeedDistance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_SubCode"></a> SubCode

```csharp
int SubCode { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_Transition"></a> Transition

```csharp
TProbingTransition Transition { get; set; }
```

#### Property Value

 [TProbingTransition](CAMAPI.ModelFormerTypes.TProbingTransition.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddCalibratePartProbeAction"></a> AddCalibratePartProbeAction\(\)

```csharp
ICamIpcCalibratePartProbeProbingAction AddCalibratePartProbeAction()
```

#### Returns

 [ICamIpcCalibratePartProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibratePartProbeProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddCalibrateToolProbeAction"></a> AddCalibrateToolProbeAction\(\)

```csharp
ICamIpcCalibrateToolProbeProbingAction AddCalibrateToolProbeAction()
```

#### Returns

 [ICamIpcCalibrateToolProbeProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCalibrateToolProbeProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddCheckBrokenToolAction"></a> AddCheckBrokenToolAction\(\)

```csharp
ICamIpcCheckBrokenToolProbingAction AddCheckBrokenToolAction()
```

#### Returns

 [ICamIpcCheckBrokenToolProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCheckBrokenToolProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddCustomPropAction"></a> AddCustomPropAction\(\)

```csharp
ICamIpcCustomProbingAction AddCustomPropAction()
```

#### Returns

 [ICamIpcCustomProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddCustomPropGroupAction"></a> AddCustomPropGroupAction\(\)

```csharp
ICamIpcCustomPropGroupProbingAction AddCustomPropGroupAction()
```

#### Returns

 [ICamIpcCustomPropGroupProbingAction](CAMIPC.ModelFormerTypes.ICamIpcCustomPropGroupProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddSetToolOffsetAction"></a> AddSetToolOffsetAction\(\)

```csharp
ICamIpcSetToolOffsetProbingAction AddSetToolOffsetAction()
```

#### Returns

 [ICamIpcSetToolOffsetProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetToolOffsetProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddSetWcsAction"></a> AddSetWcsAction\(\)

```csharp
ICamIpcSetWcsProbingAction AddSetWcsAction()
```

#### Returns

 [ICamIpcSetWcsProbingAction](CAMIPC.ModelFormerTypes.ICamIpcSetWcsProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_AddWriteToReportAction"></a> AddWriteToReportAction\(\)

```csharp
ICamIpcWriteToReportProbingAction AddWriteToReportAction()
```

#### Returns

 [ICamIpcWriteToReportProbingAction](CAMIPC.ModelFormerTypes.ICamIpcWriteToReportProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_GetAction_System_Int32_"></a> GetAction\(int\)

```csharp
ICamIpcProbingAction GetAction(int ItemIndex)
```

#### Parameters

`ItemIndex` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcProbingAction](CAMIPC.ModelFormerTypes.ICamIpcProbingAction.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingCycle_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

