# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced"></a> Interface ICamApiLatheCycleRoughingAdvanced

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[Guid("B1C2D3E4-F506-4789-A0B1-C2D3E4F50678")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiLatheCycleRoughingAdvanced
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_CheckWorkpiece"></a> CheckWorkpiece

```csharp
TLatheRoughingCheckWorkpiece CheckWorkpiece { get; set; }
```

#### Property Value

 [TLatheRoughingCheckWorkpiece](CAMAPI.ModelFormerLatheTypes.TLatheRoughingCheckWorkpiece.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_ChipBreaking"></a> ChipBreaking

```csharp
TLatheChipBreaking ChipBreaking { get; set; }
```

#### Property Value

 [TLatheChipBreaking](CAMAPI.ModelFormerLatheTypes.TLatheChipBreaking.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_Direction"></a> Direction

```csharp
TLatheRoughDirection Direction { get; set; }
```

#### Property Value

 [TLatheRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheRoughDirection.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_RoughStepType"></a> RoughStepType

```csharp
TLatheRoughStepValueType RoughStepType { get; set; }
```

#### Property Value

 [TLatheRoughStepValueType](CAMAPI.ModelFormerLatheTypes.TLatheRoughStepValueType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_RoughStock"></a> RoughStock

```csharp
TLatheStockAllowance RoughStock { get; set; }
```

#### Property Value

 [TLatheStockAllowance](CAMAPI.ModelFormerLatheTypes.TLatheStockAllowance.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_StartPoint"></a> StartPoint

```csharp
TLatheStartPoint StartPoint { get; set; }
```

#### Property Value

 [TLatheStartPoint](CAMAPI.ModelFormerLatheTypes.TLatheStartPoint.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_UseLeadsInPasses"></a> UseLeadsInPasses

```csharp
bool UseLeadsInPasses { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_UseOverlap"></a> UseOverlap

```csharp
bool UseOverlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_GetRoughStepIsCount_System_Int32__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsCount\(out int, out TResultStatus\)

```csharp
bool GetRoughStepIsCount(out int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_GetRoughStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_SetRoughStepIsCount_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsCount\(int, out TResultStatus\)

```csharp
void SetRoughStepIsCount(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughingAdvanced_SetRoughStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsDistance\(double, out TResultStatus\)

```csharp
void SetRoughStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

