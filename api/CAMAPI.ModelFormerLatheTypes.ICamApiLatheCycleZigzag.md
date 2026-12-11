# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag"></a> Interface ICamApiLatheCycleZigzag

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D3E4F506-1728-4901-C2D3-E4F50617890A")]
public interface ICamApiLatheCycleZigzag
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_AdjustStepEnabled"></a> AdjustStepEnabled

```csharp
bool AdjustStepEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_AdjustStepType"></a> AdjustStepType

```csharp
TLatheGrooveStepType AdjustStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_FinishDirection"></a> FinishDirection

```csharp
TLatheFinishDirection FinishDirection { get; set; }
```

#### Property Value

 [TLatheFinishDirection](CAMAPI.ModelFormerLatheTypes.TLatheFinishDirection.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_Passes"></a> Passes

```csharp
TLatheZigzagPasses Passes { get; set; }
```

#### Property Value

 [TLatheZigzagPasses](CAMAPI.ModelFormerLatheTypes.TLatheZigzagPasses.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_RoughStepType"></a> RoughStepType

```csharp
TLatheGrooveStepType RoughStepType { get; set; }
```

#### Property Value

 [TLatheGrooveStepType](CAMAPI.ModelFormerLatheTypes.TLatheGrooveStepType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_RoughStock"></a> RoughStock

```csharp
TLatheStockAllowance RoughStock { get; set; }
```

#### Property Value

 [TLatheStockAllowance](CAMAPI.ModelFormerLatheTypes.TLatheStockAllowance.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_WidthCompensationType"></a> WidthCompensationType

```csharp
TLatheWidthCompensationType WidthCompensationType { get; set; }
```

#### Property Value

 [TLatheWidthCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheWidthCompensationType.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_GetAdjustStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAdjustStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetAdjustStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_GetAdjustStepIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetAdjustStepIsPercent\(out double, out TResultStatus\)

```csharp
bool GetAdjustStepIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_GetRoughStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_GetRoughStepIsPercent_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsPercent\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsPercent(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_SetAdjustStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAdjustStepIsDistance\(double, out TResultStatus\)

```csharp
void SetAdjustStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_SetAdjustStepIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetAdjustStepIsPercent\(double, out TResultStatus\)

```csharp
void SetAdjustStepIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_SetRoughStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsDistance\(double, out TResultStatus\)

```csharp
void SetRoughStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzag_SetRoughStepIsPercent_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsPercent\(double, out TResultStatus\)

```csharp
void SetRoughStepIsPercent(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

