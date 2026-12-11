# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove"></a> Interface ICamApiLatheCycleGroove

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1F5BE9D8-7C63-4C0A-9B08-5A5E5FD2C4A1")]
public interface ICamApiLatheCycleGroove
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_AdjustStepEnabled"></a> AdjustStepEnabled

```csharp
bool AdjustStepEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_AdjustStepType"></a> AdjustStepType

```csharp
TLatheGrooveStepType AdjustStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_CheckWorkpiece"></a> CheckWorkpiece

```csharp
TLatheGrooveCheckWorkpiece CheckWorkpiece { get; set; }
```

#### Property Value

 [TLatheGrooveCheckWorkpiece](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCheckWorkpiece.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_CompensOffCut"></a> CompensOffCut

```csharp
TLatheGrooveCompensCut CompensOffCut { get; set; }
```

#### Property Value

 [TLatheGrooveCompensCut](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCompensCut.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_CompensOnCut"></a> CompensOnCut

```csharp
TLatheGrooveCompensCut CompensOnCut { get; set; }
```

#### Property Value

 [TLatheGrooveCompensCut](CAMAPI.ModelFormerLatheTypes.TLatheGrooveCompensCut.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_FinishDirection"></a> FinishDirection

```csharp
TLatheGrooveFinishDirection FinishDirection { get; set; }
```

#### Property Value

 [TLatheGrooveFinishDirection](CAMAPI.ModelFormerLatheTypes.TLatheGrooveFinishDirection.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_MaxScallopType"></a> MaxScallopType

```csharp
TLatheGrooveStepType MaxScallopType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_Passes"></a> Passes

```csharp
TLatheZigzagPasses Passes { get; set; }
```

#### Property Value

 [TLatheZigzagPasses](CAMAPI.ModelFormerLatheTypes.TLatheZigzagPasses.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_RoughDirection"></a> RoughDirection

```csharp
TLatheGrooveRoughDirection RoughDirection { get; set; }
```

#### Property Value

 [TLatheGrooveRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheGrooveRoughDirection.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_RoughStepType"></a> RoughStepType

```csharp
TLatheGrooveStepType RoughStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_RoughStock"></a> RoughStock

```csharp
TLatheStockAllowance RoughStock { get; set; }
```

#### Property Value

 [TLatheStockAllowance](CAMAPI.ModelFormerLatheTypes.TLatheStockAllowance.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_Side"></a> Side

```csharp
TLatheGrooveSide Side { get; set; }
```

#### Property Value

 [TLatheGrooveSide](CAMAPI.ModelFormerLatheTypes.TLatheGrooveSide.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetAdjustStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAdjustStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetAdjustStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetAdjustStepIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAdjustStepIsPercent\(out double, out TResultStatus\)

```csharp
bool GetAdjustStepIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetMaxScallopIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetMaxScallopIsDistance\(out double, out TResultStatus\)

```csharp
bool GetMaxScallopIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetMaxScallopIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetMaxScallopIsPercent\(out double, out TResultStatus\)

```csharp
bool GetMaxScallopIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetRoughStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_GetRoughStepIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsPercent\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetAdjustStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAdjustStepIsDistance\(double, out TResultStatus\)

```csharp
void SetAdjustStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetAdjustStepIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAdjustStepIsPercent\(double, out TResultStatus\)

```csharp
void SetAdjustStepIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetMaxScallopIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetMaxScallopIsDistance\(double, out TResultStatus\)

```csharp
void SetMaxScallopIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetMaxScallopIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetMaxScallopIsPercent\(double, out TResultStatus\)

```csharp
void SetMaxScallopIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetRoughStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsDistance\(double, out TResultStatus\)

```csharp
void SetRoughStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleGroove_SetRoughStepIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsPercent\(double, out TResultStatus\)

```csharp
void SetRoughStepIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

