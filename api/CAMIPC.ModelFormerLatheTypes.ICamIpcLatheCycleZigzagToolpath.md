# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath"></a> Interface ICamIpcLatheCycleZigzagToolpath

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("6F1670BE-8742-4EB6-80B4-95E68271294D")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLatheCycleZigzagToolpath
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_CannedCycle"></a> CannedCycle

```csharp
TLatheZigzagCannedCycle CannedCycle { get; set; }
```

#### Property Value

 [TLatheZigzagCannedCycle](CAMAPI.ModelFormerLatheTypes.TLatheZigzagCannedCycle.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_ChipBreakingCondition"></a> ChipBreakingCondition

```csharp
TLatheZigzagChipBreakingCondition ChipBreakingCondition { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingCondition](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingCondition.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_ChipBreakingRepetition"></a> ChipBreakingRepetition

```csharp
TLatheZigzagChipBreakingRepetition ChipBreakingRepetition { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingRepetition](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingRepetition.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_ChipBreakingReturn"></a> ChipBreakingReturn

```csharp
TLatheZigzagChipBreakingReturn ChipBreakingReturn { get; set; }
```

#### Property Value

 [TLatheZigzagChipBreakingReturn](CAMAPI.ModelFormerLatheTypes.TLatheZigzagChipBreakingReturn.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_DelayDurationType"></a> DelayDurationType

```csharp
TLatheZigzagDelayDuration DelayDurationType { get; set; }
```

#### Property Value

 [TLatheZigzagDelayDuration](CAMAPI.ModelFormerLatheTypes.TLatheZigzagDelayDuration.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_DelayEnabled"></a> DelayEnabled

```csharp
bool DelayEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_MultilayerDepthType"></a> MultilayerDepthType

```csharp
TLatheZigzagMultilayerDepthType MultilayerDepthType { get; set; }
```

#### Property Value

 [TLatheZigzagMultilayerDepthType](CAMAPI.ModelFormerLatheTypes.TLatheZigzagMultilayerDepthType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_MultilayerEnabled"></a> MultilayerEnabled

```csharp
bool MultilayerEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_MultilayerReturnType"></a> MultilayerReturnType

```csharp
TLatheZigzagMultilayerReturnType MultilayerReturnType { get; set; }
```

#### Property Value

 [TLatheZigzagMultilayerReturnType](CAMAPI.ModelFormerLatheTypes.TLatheZigzagMultilayerReturnType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SmartOverlap"></a> SmartOverlap

```csharp
TLatheZigzagSmartOverlap SmartOverlap { get; set; }
```

#### Property Value

 [TLatheZigzagSmartOverlap](CAMAPI.ModelFormerLatheTypes.TLatheZigzagSmartOverlap.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetChipBreakingRepetitionIsCount_System_Int32__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChipBreakingRepetitionIsCount\(out int, ref TExecuteContext\)

```csharp
bool GetChipBreakingRepetitionIsCount(out int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetChipBreakingRepetitionIsDepth_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChipBreakingRepetitionIsDepth\(out double, ref TExecuteContext\)

```csharp
bool GetChipBreakingRepetitionIsDepth(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetChipBreakingReturnIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChipBreakingReturnIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetChipBreakingReturnIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetChipBreakingReturnIsPercent_System_Int32__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetChipBreakingReturnIsPercent\(out int, ref TExecuteContext\)

```csharp
bool GetChipBreakingReturnIsPercent(out int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetDelayIsRevolution_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDelayIsRevolution\(out double, ref TExecuteContext\)

```csharp
bool GetDelayIsRevolution(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetDelayIsSecond_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetDelayIsSecond\(out double, ref TExecuteContext\)

```csharp
bool GetDelayIsSecond(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetMultilayerIsCount_System_Int32__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMultilayerIsCount\(out int, ref TExecuteContext\)

```csharp
bool GetMultilayerIsCount(out int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_GetMultilayerIsDepth_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetMultilayerIsDepth\(out double, ref TExecuteContext\)

```csharp
bool GetMultilayerIsDepth(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetChipBreakingRepetitionIsCount_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetChipBreakingRepetitionIsCount\(int, ref TExecuteContext\)

```csharp
void SetChipBreakingRepetitionIsCount(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetChipBreakingRepetitionIsDepth_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetChipBreakingRepetitionIsDepth\(double, ref TExecuteContext\)

```csharp
void SetChipBreakingRepetitionIsDepth(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetChipBreakingReturnIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetChipBreakingReturnIsDistance\(double, ref TExecuteContext\)

```csharp
void SetChipBreakingReturnIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetChipBreakingReturnIsPercent_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetChipBreakingReturnIsPercent\(int, ref TExecuteContext\)

```csharp
void SetChipBreakingReturnIsPercent(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetDelayIsRevolution_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDelayIsRevolution\(double, ref TExecuteContext\)

```csharp
void SetDelayIsRevolution(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetDelayIsSecond_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetDelayIsSecond\(double, ref TExecuteContext\)

```csharp
void SetDelayIsSecond(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetMultilayerIsCount_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMultilayerIsCount\(int, ref TExecuteContext\)

```csharp
void SetMultilayerIsCount(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleZigzagToolpath_SetMultilayerIsDepth_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetMultilayerIsDepth\(double, ref TExecuteContext\)

```csharp
void SetMultilayerIsDepth(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

