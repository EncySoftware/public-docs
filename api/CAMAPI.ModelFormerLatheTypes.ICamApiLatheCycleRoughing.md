# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing"></a> Interface ICamApiLatheCycleRoughing

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C2D3E4F5-0617-4890-B1C2-D3E4F5061789")]
public interface ICamApiLatheCycleRoughing
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_ChipBreaking"></a> ChipBreaking

```csharp
TLatheChipBreaking ChipBreaking { get; set; }
```

#### Property Value

 [TLatheChipBreaking](CAMAPI.ModelFormerLatheTypes.TLatheChipBreaking.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_Direction"></a> Direction

```csharp
TLatheRoughDirection Direction { get; set; }
```

#### Property Value

 [TLatheRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheRoughDirection.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_RoughStepType"></a> RoughStepType

```csharp
TLatheRoughStepValueType RoughStepType { get; set; }
```

#### Property Value

 [TLatheRoughStepValueType](CAMAPI.ModelFormerLatheTypes.TLatheRoughStepValueType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_RoughStock"></a> RoughStock

```csharp
TLatheStockAllowance RoughStock { get; set; }
```

#### Property Value

 [TLatheStockAllowance](CAMAPI.ModelFormerLatheTypes.TLatheStockAllowance.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_StartPoint"></a> StartPoint

```csharp
TLatheStartPoint StartPoint { get; set; }
```

#### Property Value

 [TLatheStartPoint](CAMAPI.ModelFormerLatheTypes.TLatheStartPoint.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_UseOverlap"></a> UseOverlap

```csharp
bool UseOverlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_GetRoughStepIsCount_System_Int32__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsCount\(out int, out TResultStatus\)

```csharp
bool GetRoughStepIsCount(out int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_GetRoughStepIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetRoughStepIsDistance\(out double, out TResultStatus\)

```csharp
bool GetRoughStepIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_SetRoughStepIsCount_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsCount\(int, out TResultStatus\)

```csharp
void SetRoughStepIsCount(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleRoughing_SetRoughStepIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRoughStepIsDistance\(double, out TResultStatus\)

```csharp
void SetRoughStepIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

