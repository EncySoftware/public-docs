# <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath"></a> Interface ICamApiLatheCycleZigzagToolpath

Namespace: [CAMAPI.ModelFormerLatheTypes](CAMAPI.ModelFormerLatheTypes.md)  
Assembly: CAMAPI.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9064B44F-C8BA-49B1-A175-1798C92F40BA")]
public interface ICamApiLatheCycleZigzagToolpath
```

## Properties

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_CannedCycle"></a> CannedCycle

```csharp
TLatheZigzagCannedCycle CannedCycle { get; set; }
```

#### Property Value

 [TLatheZigzagCannedCycle](CAMAPI.ModelFormerLatheTypes.TLatheZigzagCannedCycle.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_ChipBreakingCondition"></a> ChipBreakingCondition

```csharp
TLatheZigzagChipBreakingCondition ChipBreakingCondition { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingCondition](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingCondition.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_ChipBreakingRepetition"></a> ChipBreakingRepetition

```csharp
TLatheZigzagChipBreakingRepetition ChipBreakingRepetition { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingRepetition](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingRepetition.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_ChipBreakingReturn"></a> ChipBreakingReturn

```csharp
TLatheZigzagChipBreakingReturn ChipBreakingReturn { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingReturn](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingReturn.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_DelayDurationType"></a> DelayDurationType

```csharp
TLatheZigzagDelayDuration DelayDurationType { get; set; }
```

#### Property Value

 [TLatheZigzagDelayDuration](CAMAPI.ModelFormerLatheTypes.TLatheZigzagDelayDuration.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_DelayEnabled"></a> DelayEnabled

```csharp
bool DelayEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_MultilayerDepthType"></a> MultilayerDepthType

```csharp
TLatheZigzagMultilayerDepthType MultilayerDepthType { get; set; }
```

#### Property Value

 [TLatheZigzagMultilayerDepthType](CAMAPI.ModelFormerLatheTypes.TLatheZigzagMultilayerDepthType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_MultilayerEnabled"></a> MultilayerEnabled

```csharp
bool MultilayerEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_MultilayerReturnType"></a> MultilayerReturnType

```csharp
TLatheZigzagMultilayerReturnType MultilayerReturnType { get; set; }
```

#### Property Value

 [TLatheZigzagMultilayerReturnType](CAMAPI.ModelFormerLatheTypes.TLatheZigzagMultilayerReturnType.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SmartOverlap"></a> SmartOverlap

```csharp
TLatheZigzagSmartOverlap SmartOverlap { get; set; }
```

#### Property Value

 [TLatheZigzagSmartOverlap](CAMAPI.ModelFormerLatheTypes.TLatheZigzagSmartOverlap.md)

## Methods

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetChipBreakingRepetitionIsCount_System_Int32__CAMAPI_ResultStatus_TResultStatus__"></a> GetChipBreakingRepetitionIsCount\(out int, out TResultStatus\)

```csharp
bool GetChipBreakingRepetitionIsCount(out int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetChipBreakingRepetitionIsDepth_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetChipBreakingRepetitionIsDepth\(out double, out TResultStatus\)

```csharp
bool GetChipBreakingRepetitionIsDepth(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetChipBreakingReturnIsDistance_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetChipBreakingReturnIsDistance\(out double, out TResultStatus\)

```csharp
bool GetChipBreakingReturnIsDistance(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetChipBreakingReturnIsPercent_System_Int32__CAMAPI_ResultStatus_TResultStatus__"></a> GetChipBreakingReturnIsPercent\(out int, out TResultStatus\)

```csharp
bool GetChipBreakingReturnIsPercent(out int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetDelayIsRevolution_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetDelayIsRevolution\(out double, out TResultStatus\)

```csharp
bool GetDelayIsRevolution(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetDelayIsSecond_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetDelayIsSecond\(out double, out TResultStatus\)

```csharp
bool GetDelayIsSecond(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetMultilayerIsCount_System_Int32__CAMAPI_ResultStatus_TResultStatus__"></a> GetMultilayerIsCount\(out int, out TResultStatus\)

```csharp
bool GetMultilayerIsCount(out int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_GetMultilayerIsDepth_System_Double__CAMAPI_ResultStatus_TResultStatus__"></a> GetMultilayerIsDepth\(out double, out TResultStatus\)

```csharp
bool GetMultilayerIsDepth(out double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetChipBreakingRepetitionIsCount_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetChipBreakingRepetitionIsCount\(int, out TResultStatus\)

```csharp
void SetChipBreakingRepetitionIsCount(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetChipBreakingRepetitionIsDepth_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetChipBreakingRepetitionIsDepth\(double, out TResultStatus\)

```csharp
void SetChipBreakingRepetitionIsDepth(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetChipBreakingReturnIsDistance_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetChipBreakingReturnIsDistance\(double, out TResultStatus\)

```csharp
void SetChipBreakingReturnIsDistance(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetChipBreakingReturnIsPercent_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetChipBreakingReturnIsPercent\(int, out TResultStatus\)

```csharp
void SetChipBreakingReturnIsPercent(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetDelayIsRevolution_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetDelayIsRevolution\(double, out TResultStatus\)

```csharp
void SetDelayIsRevolution(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetDelayIsSecond_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetDelayIsSecond\(double, out TResultStatus\)

```csharp
void SetDelayIsSecond(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetMultilayerIsCount_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> SetMultilayerIsCount\(int, out TResultStatus\)

```csharp
void SetMultilayerIsCount(int Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_ModelFormerLatheTypes_ICamApiLatheCycleZigzagToolpath_SetMultilayerIsDepth_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetMultilayerIsDepth\(double, out TResultStatus\)

```csharp
void SetMultilayerIsDepth(double Value, out TResultStatus ResultStatus)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

