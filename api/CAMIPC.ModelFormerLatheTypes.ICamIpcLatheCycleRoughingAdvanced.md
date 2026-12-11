# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced"></a> Interface ICamIpcLatheCycleRoughingAdvanced

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[Guid("368BD2C7-1D4A-427C-8D48-D4F355B9CA6A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLatheCycleRoughingAdvanced
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_Direction"></a> Direction

```csharp
TLatheRoughDirection Direction { get; set; }
```

#### Property Value

 [TLatheRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheRoughDirection.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_RoughStepType"></a> RoughStepType

```csharp
TLatheRoughStepValueType RoughStepType { get; set; }
```

#### Property Value

 [TLatheRoughStepValueType](CAMAPI.ModelFormerLatheTypes.TLatheRoughStepValueType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_UseLeadsInPasses"></a> UseLeadsInPasses

```csharp
bool UseLeadsInPasses { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_UseOverlap"></a> UseOverlap

```csharp
bool UseOverlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetCheckWorkpiece_System_Boolean__System_Double__"></a> GetCheckWorkpiece\(out bool, out double\)

```csharp
void GetCheckWorkpiece(out bool Enabled, out double IgnoreGaps)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreGaps` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetChipBreaking_System_Boolean__System_Double__"></a> GetChipBreaking\(out bool, out double\)

```csharp
void GetChipBreaking(out bool Enabled, out double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetRoughStepIsCount_System_Int32__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsCount\(out int, ref TExecuteContext\)

```csharp
bool GetRoughStepIsCount(out int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetRoughStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_GetStartPoint_System_Double__System_Double__"></a> GetStartPoint\(out double, out double\)

```csharp
void GetStartPoint(out double Radial, out double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetCheckWorkpiece_System_Boolean_System_Double_"></a> SetCheckWorkpiece\(bool, double\)

```csharp
void SetCheckWorkpiece(bool Enabled, double IgnoreGaps)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`IgnoreGaps` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetChipBreaking_System_Boolean_System_Double_"></a> SetChipBreaking\(bool, double\)

```csharp
void SetChipBreaking(bool Enabled, double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetRoughStepIsCount_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsCount\(int, ref TExecuteContext\)

```csharp
void SetRoughStepIsCount(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetRoughStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughingAdvanced_SetStartPoint_System_Double_System_Double_"></a> SetStartPoint\(double, double\)

```csharp
void SetStartPoint(double Radial, double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

