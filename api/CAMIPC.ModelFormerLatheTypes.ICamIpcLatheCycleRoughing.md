# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing"></a> Interface ICamIpcLatheCycleRoughing

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F792D2E2-F68A-4348-870E-A2A6378EC98C")]
public interface ICamIpcLatheCycleRoughing
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_CompensationType"></a> CompensationType

```csharp
TLatheCompensationType CompensationType { get; set; }
```

#### Property Value

 [TLatheCompensationType](CAMAPI.ModelFormerLatheTypes.TLatheCompensationType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_Direction"></a> Direction

```csharp
TLatheRoughDirection Direction { get; set; }
```

#### Property Value

 [TLatheRoughDirection](CAMAPI.ModelFormerLatheTypes.TLatheRoughDirection.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_FinishPass"></a> FinishPass

```csharp
bool FinishPass { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_RoughStepType"></a> RoughStepType

```csharp
TLatheRoughStepValueType RoughStepType { get; set; }
```

#### Property Value

 [TLatheRoughStepValueType](CAMAPI.ModelFormerLatheTypes.TLatheRoughStepValueType.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SafeDist"></a> SafeDist

```csharp
double SafeDist { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_UseOverlap"></a> UseOverlap

```csharp
bool UseOverlap { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetChipBreaking_System_Boolean__System_Double__"></a> GetChipBreaking\(out bool, out double\)

```csharp
void GetChipBreaking(out bool Enabled, out double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetRoughStepIsCount_System_Int32__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsCount\(out int, ref TExecuteContext\)

```csharp
bool GetRoughStepIsCount(out int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetRoughStepIsDistance_System_Double__CAMIPC_ExecuteContext_TExecuteContext__"></a> GetRoughStepIsDistance\(out double, ref TExecuteContext\)

```csharp
bool GetRoughStepIsDistance(out double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetRoughStock_System_Double__System_Double__System_Double__"></a> GetRoughStock\(out double, out double, out double\)

```csharp
void GetRoughStock(out double Radial, out double Axial, out double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_GetStartPoint_System_Double__System_Double__"></a> GetStartPoint\(out double, out double\)

```csharp
void GetStartPoint(out double Radial, out double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SetChipBreaking_System_Boolean_System_Double_"></a> SetChipBreaking\(bool, double\)

```csharp
void SetChipBreaking(bool Enabled, double Length)
```

#### Parameters

`Enabled` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`Length` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SetRoughStepIsCount_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsCount\(int, ref TExecuteContext\)

```csharp
void SetRoughStepIsCount(int Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SetRoughStepIsDistance_System_Double_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetRoughStepIsDistance\(double, ref TExecuteContext\)

```csharp
void SetRoughStepIsDistance(double Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SetRoughStock_System_Double_System_Double_System_Double_"></a> SetRoughStock\(double, double, double\)

```csharp
void SetRoughStock(double Radial, double Axial, double Profile)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Profile` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleRoughing_SetStartPoint_System_Double_System_Double_"></a> SetStartPoint\(double, double\)

```csharp
void SetStartPoint(double Radial, double Axial)
```

#### Parameters

`Radial` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Axial` [double](https://learn.microsoft.com/dotnet/api/system.double)

